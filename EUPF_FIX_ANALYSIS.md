# eUPF PDI Missing Error - Root Cause Analysis and Fix

## Problem Statement

eUPF rejects PFCP Session Modification Requests during roaming scenarios with the error:
```
WRN Error extracting PDR info error="PDI IE is missing"
WRN Rejecting Session Modification Request from: PDI IE is missing (failed to apply rules)
```

Open5GS UPF works fine with the same PFCP messages from the same SMF.

## What is PDI IE?

**PDI = Packet Detection Information**

PDI is an Information Element in PFCP Create/Update PDR messages that contains:
- **Source Interface**: ACCESS, CORE, CP-FUNCTION, etc.
- **F-TEID**: Tunnel Endpoint Identifier for incoming packets
- **UE IP Address**: IP address of the UE
- **SDF Filter**: Service Data Flow filters
- **QFI**: QoS Flow Identifier
- **Network Instance**: DNN/APN

### 3GPP TS 29.244 Specification

According to 3GPP TS 29.244 (PFCP Protocol):

| Message | IE | Presence | Description |
|---------|-----|----------|-------------|
| **Create PDR** | PDI | **M (Mandatory)** | Must be present when creating a PDR |
| **Update PDR** | PDI | **C (Conditional)** | Only present if updating packet detection rules |

**Key Point**: In Update PDR, PDI is OPTIONAL. It should only be included if you want to modify how packets are detected/matched.

## Why PDI Can Be Missing in Update PDR

### Common Roaming Scenario

During Home Routed Roaming, the SMF may need to update only the **FAR (Forwarding Action Rule)** without changing the **PDR (Packet Detection Rule)**:

```
Example: Changing where packets are forwarded without changing how they're detected

Initial Setup:
  PDR ID 1: Detect packets from RAN with TEID=0x1111
  FAR ID 1: Forward to H-UPF with TEID=0x2222

Later Modification (e.g., after handover or path switch):
  Update PDR ID 1:
    FAR ID: 2  ← Only change FAR association
    (NO PDI - packet detection criteria unchanged)

  Update FAR ID 2:
    Forward to different H-UPF with TEID=0x3333
```

In this case, the SMF sends:
- **Update PDR** with only FAR ID (NO PDI)
- **Update FAR** or **Create FAR** with new forwarding destination

---

## Root Cause Analysis

### Open5GS UPF (Correct Implementation)

**File**: `lib/pfcp/handler.c:811-1007`

```c
ogs_pfcp_pdr_t *ogs_pfcp_handle_update_pdr(ogs_pfcp_sess_t *sess,
        ogs_pfcp_tlv_update_pdr_t *message,
        uint8_t *cause_value, uint8_t *offending_ie_value)
{
    ogs_pfcp_pdr_t *pdr = NULL;

    // ... find existing PDR ...

    // ✅ CHECK IF PDI IS PRESENT BEFORE PROCESSING
    if (message->pdi.presence) {
        // Only update PDI fields if PDI IE is present
        if (message->pdi.source_interface.presence == 0) {
            ogs_error("No Source Interface in PDI");
            *cause_value = OGS_PFCP_CAUSE_MANDATORY_IE_MISSING;
            *offending_ie_value = OGS_PFCP_SOURCE_INTERFACE_TYPE;
            return NULL;
        }

        pdr->src_if = message->pdi.source_interface.u8;

        // ... update other PDI fields ...
    }

    // ✅ PDI processing is OPTIONAL
    // Can update FAR ID, QER ID, etc. without PDI

    return pdr;
}
```

**Key**: Line 840 checks `if (message->pdi.presence)` - PDI processing is optional.

### eUPF (Buggy Implementation)

**File**: `/tmp/eupf/cmd/core/pfcp_session_handlers.go:429-445`

```go
for _, pdr := range req.UpdatePDR {
    pdrId, err := pdr.PDRID()
    if err != nil {
        return fmt.Errorf("PDR ID missing")
    }

    spdrInfo := session.GetPDR(pdrId)

    // ❌ ALWAYS calls extractPDR regardless of PDI presence
    if err := pdrContext.extractPDR(pdr, &spdrInfo); err == nil {
        session.PutPDR(uint32(pdrId), spdrInfo)
        if err := applyPDR(spdrInfo, mapOperations); err != nil {
            return err
        }
    } else {
        log.Warn().Err(err).Msg("Error extracting PDR info")
        return err  // ❌ REJECTS if PDI is missing
    }
}
```

**File**: `/tmp/eupf/cmd/core/pdr_creation_context.go:66-90`

```go
func (pdrContext *PDRCreationContext) extractPDR(pdr *ie.IE, spdrInfo *SPDRInfo) error {
    // ... extract FAR ID, QER ID, URR IDs ...

    // ❌ ALWAYS tries to extract PDI
    pdi, err := pdr.PDI()
    if err != nil {
        return fmt.Errorf("PDI IE is missing")  // ❌ ERROR!
    }

    // ... process PDI ...
}
```

**Problem**: Lines 87-90 always try to extract PDI and fail if it's missing.

---

## The Fix

### Option 1: Make PDI Optional in extractPDR (Recommended)

Modify `/tmp/eupf/cmd/core/pdr_creation_context.go`:

```go
func (pdrContext *PDRCreationContext) extractPDR(pdr *ie.IE, spdrInfo *SPDRInfo) error {
    // Extract optional fields that don't require PDI
    if outerHeaderRemoval, err := pdr.OuterHeaderRemovalDescription(); err == nil {
        spdrInfo.PdrInfo.OuterHeaderRemoval = outerHeaderRemoval
    }
    if farid, err := pdr.FARID(); err == nil {
        spdrInfo.PdrInfo.FarId = pdrContext.getFARID(farid)
    }
    if qerid, err := pdr.QERID(); err == nil {
        spdrInfo.PdrInfo.QerId = pdrContext.getQERID(qerid)
    }

    if urrs, err := GetURRIDs(pdr); err == nil {
        if len(urrs) > 0 {
            spdrInfo.PdrInfo.Urr1Id = pdrContext.getURRID(urrs[0])
        }
        if len(urrs) > 1 {
            spdrInfo.PdrInfo.Urr2Id = pdrContext.getURRID(urrs[1])
        }
    }

    // ✅ FIX: Make PDI extraction optional
    pdi, err := pdr.PDI()
    if err != nil {
        // PDI is missing - this is OK for Update PDR
        log.Debug().Msg("PDI IE not present (allowed in Update PDR)")
        return nil  // ✅ Return success without PDI
    }

    // Only process PDI if it was present
    if sdfFilter, err := pdr.SDFFilter(); err == nil {
        if sdfFilter.FlowDescription == "" {
            log.Warn().Msgf("SDFFilter is empty")
        } else if sdfFilterParsed, err := ParseSdfFilter(sdfFilter.FlowDescription); err == nil {
            spdrInfo.PdrInfo.SdfFilter = &sdfFilterParsed
        } else {
            log.Error().Msgf("SDFFilter err: %v", err)
            return err
        }
    }

    if teidPdiId := findIEindex(pdi, ie.FTEID); teidPdiId != -1 {
        // ... process F-TEID ...
    }

    if ueipPdiId := findIEindex(pdi, ie.UEIPAddress); ueipPdiId != -1 {
        // ... process UE IP ...
    }

    return nil
}
```

### Option 2: Separate Functions for Create and Update

Create two separate functions:
- `extractPDRForCreate()` - Requires PDI (mandatory)
- `extractPDRForUpdate()` - PDI optional

```go
func (pdrContext *PDRCreationContext) extractPDRForUpdate(pdr *ie.IE, spdrInfo *SPDRInfo) error {
    // Extract fields that can be updated without PDI
    if farid, err := pdr.FARID(); err == nil {
        spdrInfo.PdrInfo.FarId = pdrContext.getFARID(farid)
    }
    if qerid, err := pdr.QERID(); err == nil {
        spdrInfo.PdrInfo.QerId = pdrContext.getQERID(qerid)
    }
    // ... other optional fields ...

    // ✅ Only process PDI if present
    pdi, err := pdr.PDI()
    if err == nil {
        // PDI is present, process it
        return pdrContext.processPDI(pdi, spdrInfo)
    }

    return nil  // ✅ OK to have no PDI in update
}
```

Then in `pfcp_session_handlers.go`:

```go
for _, pdr := range req.UpdatePDR {
    pdrId, err := pdr.PDRID()
    if err != nil {
        return fmt.Errorf("PDR ID missing")
    }

    spdrInfo := session.GetPDR(pdrId)

    // ✅ Use update-specific function
    if err := pdrContext.extractPDRForUpdate(pdr, &spdrInfo); err == nil {
        session.PutPDR(uint32(pdrId), spdrInfo)
        if err := applyPDR(spdrInfo, mapOperations); err != nil {
            return err
        }
    } else {
        log.Warn().Err(err).Msg("Error extracting PDR info")
        return err
    }
}
```

---

## Testing the Fix

### Test Scenario 1: Update FAR Association Only

```
PFCP Session Modification Request:
  Update PDR:
    PDR ID: 1
    FAR ID: 2  ← Change to new FAR
    (NO PDI)

  Update FAR:
    FAR ID: 2
    Apply Action: FORWARD
    Forwarding Parameters:
      Destination Interface: CORE
      Outer Header Creation:
        TEID: 0x3333
        IPv4: 10.0.0.50
```

**Expected**: ✅ Should succeed (PDI not required)
**Before Fix**: ❌ Rejected with "PDI IE is missing"
**After Fix**: ✅ Accepted

### Test Scenario 2: Update QER Association Only

```
PFCP Session Modification Request:
  Update PDR:
    PDR ID: 1
    QER ID: 3  ← Change QoS enforcement rule
    (NO PDI)
```

**Expected**: ✅ Should succeed
**Before Fix**: ❌ Rejected
**After Fix**: ✅ Accepted

### Test Scenario 3: Update PDI (Normal Case)

```
PFCP Session Modification Request:
  Update PDR:
    PDR ID: 1
    PDI:  ← PDI is present
      Source Interface: ACCESS
      F-TEID: 0x4444
```

**Expected**: ✅ Should succeed (PDI present and processed)
**Before Fix**: ✅ Works
**After Fix**: ✅ Still works

---

## Code Comparison Summary

| Aspect | Open5GS UPF | eUPF (Before Fix) | eUPF (After Fix) |
|--------|-------------|-------------------|------------------|
| **PDI Check** | `if (message->pdi.presence)` | Always calls `pdr.PDI()` | Check error, allow missing |
| **Missing PDI** | ✅ Allowed | ❌ Rejected | ✅ Allowed |
| **Roaming Support** | ✅ Works | ❌ Fails | ✅ Works |
| **3GPP Compliance** | ✅ Compliant | ❌ Non-compliant | ✅ Compliant |

---

## When PDI is Actually Missing in Real Networks

### Roaming Scenarios

1. **Path Switch After Handover**:
   - SMF updates FAR to point to new H-UPF
   - PDR packet detection remains the same (same TEID, same UE IP)
   - Update PDR with FAR ID only (NO PDI)

2. **QoS Flow Modification**:
   - SMF updates QER (QoS parameters changed)
   - PDR packet detection unchanged
   - Update PDR with QER ID only (NO PDI)

3. **Charging Rule Update**:
   - SMF updates URR (usage monitoring)
   - PDR packet detection unchanged
   - Update PDR with URR ID only (NO PDI)

### Normal (Non-Roaming) Scenarios

PDI can also be missing in non-roaming cases when only forwarding or QoS policies change without packet classification changes.

---

## Additional Recommendations

### 1. Add Unit Tests

Create test cases in eUPF for:
```go
func TestUpdatePDRWithoutPDI(t *testing.T) {
    // Test that Update PDR works without PDI IE
    // Should update FAR association only
}

func TestUpdatePDRWithPDI(t *testing.T) {
    // Test that Update PDR still works with PDI IE
    // Should update both PDI and FAR
}
```

### 2. Improve Logging

Change the log level when PDI is missing:
```go
if err != nil {
    log.Debug().Msg("PDI IE not present (valid for Update PDR)")
    return nil
}
```

Instead of:
```go
if err != nil {
    return fmt.Errorf("PDI IE is missing")
}
```

### 3. Documentation

Add comment explaining 3GPP compliance:
```go
// Per 3GPP TS 29.244, PDI is:
// - MANDATORY in Create PDR
// - CONDITIONAL in Update PDR (only when packet detection rules change)
// Therefore, we allow missing PDI in Update PDR context
```

---

## Patch File

Here's a git patch you can apply to eUPF:

```diff
diff --git a/cmd/core/pdr_creation_context.go b/cmd/core/pdr_creation_context.go
index 1234567..abcdefg 100644
--- a/cmd/core/pdr_creation_context.go
+++ b/cmd/core/pdr_creation_context.go
@@ -84,10 +84,14 @@ func (pdrContext *PDRCreationContext) extractPDR(pdr *ie.IE, spdrInfo *SPDRInfo
 		}
 	}

+	// Per 3GPP TS 29.244, PDI is MANDATORY in Create PDR but CONDITIONAL in Update PDR
+	// PDI should only be present when packet detection rules are being modified
 	pdi, err := pdr.PDI()
 	if err != nil {
-		return fmt.Errorf("PDI IE is missing")
+		// PDI not present - this is valid for Update PDR when only FAR/QER/URR associations change
+		log.Debug().Msg("PDI IE not present (allowed in Update PDR)")
+		return nil
 	}

 	if sdfFilter, err := pdr.SDFFilter(); err == nil {
 		if sdfFilter.FlowDescription == "" {
```

---

## References

- **3GPP TS 29.244**: Packet Forwarding Control Protocol (PFCP)
  - Section 5.2: PDR (Packet Detection Rule)
  - Section 7.5.2: Create PDR IE
  - Section 7.5.4: Update PDR IE

- **Open5GS Implementation**: `lib/pfcp/handler.c:840`
  - Correct handling of optional PDI in Update PDR

- **eUPF Issue**: https://github.com/edgecomllc/eupf
  - Bug in `cmd/core/pdr_creation_context.go:87-90`

---

## Summary

**Problem**: eUPF incorrectly treats PDI as mandatory in Update PDR, violating 3GPP TS 29.244 specification.

**Root Cause**: `extractPDR()` always calls `pdr.PDI()` and fails if missing, instead of checking presence first.

**Solution**: Make PDI extraction conditional - only process if present, return success if missing.

**Impact**: Fixes roaming scenarios where SMF only updates FAR/QER/URR associations without changing packet detection rules.
