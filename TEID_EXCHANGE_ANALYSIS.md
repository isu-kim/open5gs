# TEID Exchange Detailed Analysis

## The Mystery: Where is the TEID?

You observed:
- GTP-U packets show TEID changes between UPF1 and UPF2
- You captured all packets (SCTP, PFCP, etc.)
- You CANNOT find the TEID value in any control plane packets

## Two Possible Scenarios

###  Scenario 1: UPF Allocates TEID (Choose ID = 1)

**Message Flow:**
```
1. SMF → UPF: PFCP Session Establishment Request
   Create PDR:
     PDR ID: 1
     PDI:
       Source Interface: ACCESS (or CORE for roaming)
       Local F-TEID:
         Choose ID (ch): 1  ← UPF should allocate
         IPv4/IPv6: (address of UPF interface)
         TEID: 0x00000000  ← Ignored, will be allocated by UPF

2. UPF → SMF: PFCP Session Establishment Response
   Created PDR:
     PDR ID: 1
     Local F-TEID:
       IPv4/IPv6: (actual interface address)
       TEID: 0x12345678  ← ALLOCATED BY UPF *** THIS IS THE TEID ***
```

### Scenario 2: SMF Allocates TEID (Choose ID = 0)

**Message Flow:**
```
1. SMF → UPF: PFCP Session Establishment Request
   Create PDR:
     PDR ID: 1
     PDI:
       Source Interface: ACCESS
       Local F-TEID:
         Choose ID (ch): 0  ← SMF allocated
         IPv4/IPv6: (address)
         TEID: 0x87654321  ← PROVIDED BY SMF *** THIS IS THE TEID ***

2. UPF → SMF: PFCP Session Establishment Response
   Created PDR:
     PDR ID: 1
     *** NO Local F-TEID (already provided in request) ***
```

## Critical Question: Which Message Contains the Peer's TEID?

The TEID that one UPF uses to **send** to another UPF is configured in the **FAR** (Forwarding Action Rule), not the PDR:

```
SMF → UPF1: PFCP Session Establishment Request
  Create FAR:
    FAR ID: 1
    Apply Action: FORWARD
    Forwarding Parameters:
      Destination Interface: CORE (N9 for roaming)
      Outer Header Creation:
        GTP-U/UDP/IPv4 (or IPv6)
        TEID: 0xAABBCCDD  ← TEID OF PEER UPF (UPF2) *** HERE ***
        IPv4 Address: <UPF2's N9 IP address>
```

## For Home Routed Roaming: The Complete Flow

### Step 1: H-UPF Allocates Its N9 TEID

```
H-SMF → H-UPF: Session Establishment Request
  Create PDR (uplink from V-UPF):
    Local F-TEID: ch=1 (H-UPF allocates)

H-UPF → H-SMF: Session Establishment Response
  Created PDR:
    Local F-TEID: TEID=0x11111111  ← H-UPF's N9 TEID
```

### Step 2: H-SMF Sends to V-SMF via N16

**THIS IS NOT PFCP - IT'S HTTP/SBI!**

```
H-SMF → V-SMF: HTTP POST (Nsmf_PDUSession_Create Response)
  JSON Body:
    {
      "n9ForwardingTunnel": {
        "gtpTunnel": {
          "gtpTeid": "0x11111111",  ← H-UPF's N9 TEID ***
          "ipv4Addr": "<H-UPF N9 IP>"
        }
      }
    }
```

### Step 3: V-SMF Configures V-UPF

```
V-SMF → V-UPF: Session Establishment Request
  Create FAR (uplink to H-UPF):
    Forwarding Parameters:
      Outer Header Creation:
        TEID: 0x11111111  ← H-UPF's N9 TEID (from Step 2) ***
        IPv4 Address: <H-UPF N9 IP>
```

## Why You're Not Seeing It

### Possible Reason 1: Looking at Wrong Interface

- **N4 (PFCP)** between SMF and UPF: Contains TEID in Create PDR / Create FAR
- **N16 (SBI/HTTP)** between SMFs: Contains TEID in JSON payload
- **You need to capture BOTH!**

### Possible Reason 2: Wireshark Decoding Issue

The PFCP protocol has complex nested TLVs:
```
PFCP Session Establishment Request
  └─ Create PDR [IE Type 1]
      └─ PDI [IE Type 2]
          └─ Local F-TEID [IE Type 21]
              └─ Choose ID flag (bit in first byte)
              └─ TEID (4 bytes)
              └─ IPv4/IPv6 address
```

**Check**: Did Wireshark properly decode the "Outer Header Creation" IE in the FAR? This is where the peer's TEID is!

### Possible Reason 3: FTUP (F-TEID Allocation by User Plane)

If the UPF has "FTUP" feature disabled:
- SMF allocates ALL TEIDs
- TEIDs are in the PFCP Request, not Response
- You should see them in "Create PDR" → "Local F-TEID" with ch=0

Code reference: `src/upf/n4-handler.c:218-227`:
```c
if (restoration_indication == true ||
    ogs_pfcp_self()->up_function_features.ftup == 0)
```

## Debugging Steps

### 1. Capture on BOTH N4 Interfaces

```bash
# On V-UPF side
tcpdump -i any port 8805 -w v-upf-n4.pcap

# On H-UPF side
tcpdump -i any port 8805 -w h-upf-n4.pcap
```

### 2. Capture N16/SBI Between SMFs

```bash
# HTTP/2 on port 7777 or 8000 (depends on config)
tcpdump -i any 'port 7777 or port 8000' -w smf-sbi.pcap
```

### 3. Wireshark Filter

```
pfcp.session_establishment_request or pfcp.session_establishment_response
```

### 4. Look for These Specific IEs

**In Request:**
- IE 1: Create PDR
  - IE 2: PDI
    - IE 21: F-TEID (check TEID value and ch flag)
- IE 3: Create FAR
  - IE 4: Forwarding Parameters
    - IE 84: Outer Header Creation ← **PEER'S TEID IS HERE**

**In Response:**
- IE 8: Created PDR
  - IE 21: F-TEID (only if ch=1 in request)

## Example Wireshark Output

When you expand the PFCP message in Wireshark, you should see:

```
Packet Forwarding Control Protocol
  Header
  Session Establishment Request
    Create PDR
      PDR ID: 1
      Precedence: 100
      PDI
        Source Interface: 0 (ACCESS)
        Local F-TEID
          TEID: 0x12340000  ← THIS
          IPv4: 192.168.1.100
    Create FAR
      FAR ID: 1
      Apply Action: 0x02 (FORWARD)
      Forwarding Parameters
        Destination Interface: 1 (CORE)
        Outer Header Creation
          Description: 0x0100 (GTP-U/UDP/IPv4)
          TEID: 0xABCD1234  ← THIS IS PEER UPF'S TEID
          IPv4 Address: 10.0.0.50
```

## What to Check Next

1. **Verify you captured N4 interface** (not just N3 or N9)
2. **Check if Wireshark decoded PFCP properly** (should show all IEs)
3. **Look in "Create FAR" → "Outer Header Creation"** for peer's TEID
4. **Check SBI/HTTP traffic between SMFs** for TEID in JSON

If you share:
- A screenshot of the PFCP message decoded in Wireshark
- The GTP-U TEID you see in traffic
- Which interfaces you captured

I can tell you exactly where to find the corresponding TEID configuration.
