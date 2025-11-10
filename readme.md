# Open5GS UPF Roaming Traffic Analysis Report

## Executive Summary

This report analyzes how the User Plane Function (UPF) in Open5GS handles roaming traffic, specifically addressing the TEID (Tunnel Endpoint Identifier) management between UPF instances during Home Routed Roaming scenarios.

## Key Finding

**The TEID values for UPF-to-UPF communication are NOT explicitly sent in separate signaling packets between UPFs.** Instead, they are pre-configured through the PFCP (Packet Forwarding Control Protocol) interface by the SMF (Session Management Function) during session establishment/modification procedures.

---

## 1. Architecture Overview

### 1.1 Components Involved

- **V-UPF (Visited UPF)**: Located in the Visited PLMN (VPLMN)
- **H-UPF (Home UPF)**: Located in the Home PLMN (HPLMN)
- **V-SMF (Visited SMF)**: Controls the V-UPF via N4/PFCP interface
- **H-SMF (Home SMF)**: Controls the H-UPF via N4/PFCP interface
- **SEPP**: Handles control plane security between PLMNs (not involved in user plane TEID management)

### 1.2 Home Routed Roaming Interfaces

```
For V-UPF (VPLMN):
  Downlink:  PDR->src_if = N9-for-roaming → FAR->dst_if = N3 (to RAN)
  Uplink:    PDR->src_if = N3 (from RAN) → FAR->dst_if = N9-for-roaming

For H-UPF (HPLMN):
  Downlink:  PDR->src_if = N6 (from DN) → FAR->dst_if = N9-for-roaming
  Uplink:    PDR->src_if = N9-for-roaming → FAR->dst_if = N6 (to DN)
```

---

## 2. TEID Management Mechanism

### 2.1 PFCP-Based Configuration

The TEID values are configured through **PFCP Session Establishment/Modification** messages:

1. **SMF creates PDR (Packet Detection Rule)**:
   - Contains F-TEID (Fully Qualified TEID) for **incoming** packets
   - Stored in `pdr->f_teid.teid` and `pdr->f_teid.addr`
   - Location: `lib/pfcp/context.h:183-184`

2. **SMF creates FAR (Forwarding Action Rule)**:
   - Contains Outer Header Creation with TEID for **outgoing** packets
   - Stored in `far->outer_header_creation.teid` and `far->outer_header_creation.addr`
   - Location: `lib/pfcp/context.h:258-259`

### 2.2 Code Flow for TEID Configuration

#### Session Establishment (SMF Side)
```
src/smf/n4-build.c:smf_5gc_n4_build_session_establishment_request()
  └─> lib/pfcp/build.c:ogs_pfcp_build_create_pdr()
      └─> Includes F-TEID for incoming traffic
  └─> lib/pfcp/build.c:ogs_pfcp_build_create_far()
      └─> Includes Outer Header Creation with TEID for outgoing traffic
```

#### Session Establishment (UPF Side)
```
src/upf/n4-handler.c:upf_n4_handle_session_establishment_request()
  └─> lib/pfcp/handler.c:ogs_pfcp_handle_create_pdr()
      └─> Stores F-TEID in PDR structure
  └─> lib/pfcp/handler.c:ogs_pfcp_handle_create_far()
      └─> Stores Outer Header Creation (including TEID) in FAR structure
```

### 2.3 Example TEID Configuration

For a roaming session, the SMF configures:

**On V-UPF:**
- **Uplink PDR**: F-TEID from RAN (allocated by V-UPF or assigned by V-SMF)
- **Uplink FAR**: Outer Header Creation with TEID = H-UPF's allocated TEID for N9
- **Downlink PDR**: F-TEID from H-UPF (provided by H-SMF via N16 interface)
- **Downlink FAR**: Outer Header Creation with TEID = RAN's allocated TEID

**On H-UPF:**
- **Uplink PDR**: F-TEID from V-UPF (allocated by H-UPF, communicated back to V-SMF)
- **Uplink FAR**: No outer header (forwards to N6/Data Network)
- **Downlink PDR**: From N6 (no TEID, uses UE IP lookup)
- **Downlink FAR**: Outer Header Creation with TEID = V-UPF's allocated TEID

---

## 3. Packet Processing Flow

### 3.1 Uplink (UE → V-UPF → H-UPF → Internet)

**At V-UPF:**
```c
// Receive GTP-U packet from RAN
lib/pfcp/handler.c:265-276 (Line 265-276)

1. Packet arrives with TEID_RAN
2. Match PDR by TEID → finds uplink PDR
3. PDR points to FAR with destination = N9-for-roaming
4. FAR contains outer_header_creation.teid = TEID_H_UPF_N9
5. Encapsulate with new GTP-U header:
   - TEID = far->outer_header_creation.teid (TEID_H_UPF_N9)
   - Destination IP = H-UPF N9 address
```
Code: `lib/pfcp/handler.c:300` and `lib/pfcp/path.c:433`

**At H-UPF:**
```c
// Receive GTP-U packet from V-UPF
1. Packet arrives with TEID_H_UPF_N9
2. Match PDR by TEID → finds uplink PDR
3. Remove GTP-U header
4. Forward to N6 (Data Network)
```

### 3.2 Downlink (Internet → H-UPF → V-UPF → UE)

**At H-UPF:**
```c
// Receive IP packet from N6
1. Packet arrives from Data Network
2. Lookup UE IP → find session → find downlink PDR
3. PDR points to FAR with destination = N9-for-roaming
4. FAR contains outer_header_creation.teid = TEID_V_UPF_N9
5. Encapsulate with GTP-U header:
   - TEID = far->outer_header_creation.teid (TEID_V_UPF_N9)
   - Destination IP = V-UPF N9 address
```

**At V-UPF:**
```c
// Receive GTP-U packet from H-UPF
1. Packet arrives with TEID_V_UPF_N9
2. Match PDR by TEID → finds downlink PDR
3. PDR points to FAR with destination = N3
4. Re-encapsulate with new TEID = TEID_RAN
5. Send to RAN
```

### 3.3 Special Handling for Roaming

Code location: `lib/pfcp/handler.c:240-276`

```c
if ((pdr->src_if == OGS_PFCP_INTERFACE_CORE &&
     pdr->src_if_type == OGS_PFCP_3GPP_INTERFACE_TYPE_N9_FOR_ROAMING) ||
    (far->dst_if == OGS_PFCP_INTERFACE_CORE &&
     far->dst_if_type == OGS_PFCP_3GPP_INTERFACE_TYPE_N9_FOR_ROAMING)) {
    /*
     * For Home Routed Roaming, when the UPF is located in the VPLMN,
     * only the TEID in the GTP header is modified. Since the TEID
     * can only exist in the Outer Header Creator during the Activation
     * process, it is not filled in at this stage.
     *
     * The TEID might be determined later due to buffering, so it is
     * filled in during the GPDU transmission stage.
     */
    ogs_pkbuf_push(sendbuf, len);
}
```

This code preserves the original GTP-U header and only updates the TEID when forwarding between UPFs.

---

## 4. TEID Coordination Between SMFs

### 4.1 The SMF-to-SMF Communication

In Home Routed Roaming, the V-SMF and H-SMF communicate via the **N16 interface** (or through the SEPP when inter-PLMN):

1. **H-SMF allocates TEID** on H-UPF for incoming N9 traffic
2. **H-SMF sends TEID to V-SMF** via N16 (Create SM Context Response)
3. **V-SMF configures V-UPF** with the H-UPF's TEID in the uplink FAR
4. **V-UPF allocates TEID** for its N9 interface
5. **V-SMF sends TEID to H-SMF** via N16 (Update SM Context Request)
6. **H-SMF configures H-UPF** with the V-UPF's TEID in the downlink FAR

### 4.2 Code Evidence

**SMF Context Macros** (`src/smf/context.h:462-519`):
```c
#define HOME_ROUTED_ROAMING_IN_VSMF(__sESS) \
    ((__sESS) && (__sESS)->h_smf_uri)

#define HOME_ROUTED_ROAMING_IN_HSMF(__sESS) \
    ((__sESS) && (__sESS)->vsmf_pdu_session_uri)
```

**Interface Type Configuration** (`src/smf/context.c:2113-2137`):
```c
if (HOME_ROUTED_ROAMING_IN_HSMF(sess))
    ul_pdr->src_if_type = OGS_PFCP_3GPP_INTERFACE_TYPE_N9_FOR_ROAMING;
else
    ul_pdr->src_if_type = OGS_PFCP_3GPP_INTERFACE_TYPE_N3_3GPP_ACCESS;
```

---

## 5. Why No Explicit TEID Signaling Between UPFs

### 5.1 The Question
You observed that:
- UPF → RAN uses explicit signaling (SCTP/NGAP) to communicate TEID
- UPF → UPF shows TEID changes in pcap but no explicit TEID exchange packets

### 5.2 The Answer

**UPFs do NOT directly signal to each other.** The TEID coordination happens through the control plane (SMF):

1. **Control Plane (N4/PFCP)**: SMFs exchange TEID information via N16 interface
2. **User Plane (N9 GTP-U)**: UPFs simply forward packets using pre-configured TEIDs

This is fundamentally different from the RAN case where:
- **RAN TEIDs are allocated dynamically** during handover/setup
- **RAN needs real-time TEID updates** via NGAP/S1AP messages
- **UPF TEIDs are pre-configured** during PFCP session establishment

### 5.3 Network Perspective

From a packet capture perspective:
- **You see GTP-U packets** with different TEIDs on N9 interface
- **You don't see TEID negotiation** because it happened earlier via PFCP
- **PFCP messages (port 8805)** contain the TEID information during session setup
- **GTP-U packets (port 2152)** use those pre-configured TEIDs

---

## 6. SEPP Role in Roaming

### 6.1 SEPP Function

The SEPP (Security Edge Protection Proxy) is a **control plane** function that:
- Provides security for SBI (Service Based Interface) messages between PLMNs
- Handles encryption/decryption and message filtering
- Located at the border of each PLMN

**Location**: `src/sepp/`

### 6.2 SEPP is NOT Involved in User Plane

SEPP:
- ✅ Secures HTTP/2 SBI messages (N16 between SMFs, etc.)
- ✅ Handles N32 interface for inter-SEPP communication
- ❌ Does NOT process user plane GTP-U packets
- ❌ Does NOT handle TEID management
- ❌ Does NOT see N9 traffic between UPFs

---

## 7. Code References

### 7.1 Key Files for Understanding UPF Roaming

| File | Purpose |
|------|---------|
| `src/upf/gtp-path.c` | GTP-U packet reception and processing |
| `src/upf/n4-handler.c` | PFCP message handling (session establishment) |
| `lib/pfcp/handler.c` | PDR packet processing logic |
| `lib/pfcp/path.c` | GTP-U packet transmission |
| `lib/pfcp/context.h` | PDR and FAR data structures |
| `lib/pfcp/build.c` | PFCP message building (SMF side) |
| `src/smf/context.c` | SMF session context and roaming detection |

### 7.2 Critical Code Sections

**TEID Reception** (`src/upf/gtp-path.c:404-462`):
- Line 404: Lookup PFCP object by TEID
- Line 462: Match PDR by TEID and QFI

**TEID Transmission** (`lib/pfcp/path.c:398-437`):
- Line 433: Send GTP-U with `far->outer_header_creation.teid`

**Roaming Detection** (`lib/pfcp/handler.c:240-276`):
- Lines 240-247: Check for N9-for-roaming interface type
- Lines 266-274: Special handling for roaming TEID modification

---

## 8. Summary and Conclusion

### 8.1 How TEID Works in UPF-to-UPF Roaming

1. **TEIDs are pre-configured**, not dynamically signaled between UPFs
2. **SMFs coordinate** TEID allocation via N16 interface (control plane)
3. **PFCP establishes** the TEID mappings in each UPF
4. **UPFs simply forward** packets using the pre-configured TEID values
5. **No user plane signaling** is needed between UPFs for TEID

### 8.2 Comparison: UPF-RAN vs UPF-UPF

| Aspect | UPF → RAN | UPF → UPF |
|--------|-----------|-----------|
| **TEID Signaling** | Explicit (NGAP over SCTP) | Pre-configured (PFCP) |
| **When Configured** | During handover/setup | During PFCP session establishment |
| **Control Protocol** | NGAP/S1AP | PFCP (N4 interface) |
| **Visibility in Pcap** | You see NGAP messages | You only see result (GTP-U with TEID) |
| **Dynamic Updates** | Yes (frequent) | Rare (only on session modification) |

### 8.3 Why You Don't See TEID Packets

- TEID values are exchanged in **PFCP messages** (port 8805), not in GTP-U
- PFCP messages happen **before** user plane traffic starts
- If you capture N4 interface (SMF ↔ UPF), you'll see the TEID configuration
- On N9 interface (UPF ↔ UPF), you only see the **result** (GTP-U with configured TEIDs)

### 8.4 The "Hidden" Configuration

The TEID coordination is "hidden" in the sense that:
- It's done at session establishment time, not during traffic flow
- It uses a different protocol (PFCP) than the user plane (GTP-U)
- It's often not captured in the same trace as user plane traffic
- The configuration happens in the control plane, results appear in user plane

---

## 9. Recommendations for Verification

To observe the complete TEID coordination process:

1. **Capture PFCP traffic** (N4 interface, port 8805):
   ```bash
   tcpdump -i any port 8805 -w pfcp.pcap
   ```

2. **Capture GTP-U traffic** (N9 interface, port 2152):
   ```bash
   tcpdump -i any port 2152 -w gtpu.pcap
   ```

3. **Analyze PFCP messages**:
   - Look for `Session Establishment Request/Response`
   - Check `Create PDR` for F-TEID (incoming TEID)
   - Check `Create FAR` for Outer Header Creation (outgoing TEID)

4. **Correlate with GTP-U**:
   - Match TEIDs in PFCP messages with TEIDs in GTP-U headers
   - Verify that FAR's `outer_header_creation.teid` matches outgoing GTP-U TEID
   - Verify that PDR's `f_teid.teid` matches incoming GTP-U TEID

---

## Document Metadata

- **Analysis Date**: 2025-11-10
- **Open5GS Version**: Based on current main branch
- **Analyzed Components**: UPF, SMF, SEPP
- **Key Standards**: 3GPP TS 29.244 (PFCP), 3GPP TS 29.281 (GTP-U), 3GPP TS 23.501 (5GC Architecture)
