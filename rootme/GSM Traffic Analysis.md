---
tags:
  - ctf
  - htb
  - root-me
  - wireshark
  - gsm
  - sms-pdu
  - packet-analysis
  - nokia-isi
date: 2026-05-04
type: lab
platform: Root-Me
difficulty: medium
category: network
---
# Root-Me — GSM Traffic: Global System for Mobile Communication

## Challenge Info

|Field|Value|
|---|---|
|Platform|Root-Me|
|Category|Packet Capture Analysis|
|Points|25|
|Author|koma (April 2012)|
|Difficulty|Easy|

**Statement:**

> You have been asked to check the network traffic file enclosed. Report your findings to your caller, even if it seems the trace was truncated.

> [!tip] Key hint "Even if it seems the trace was truncated" — this tells you the SMS payload is **incomplete** in the capture. The partial decoded message _is_ the answer. Don't go looking for a complete string.

---

## Initial Recon

### What is the protocol?

Opening the `.pcap` and checking `Statistics → Protocol Hierarchy` reveals **ISI** frames — not raw GSM air interface.

> [!info] ISI = Nokia Intelligent Service Interface This is a **proprietary Nokia protocol** used between a Nokia phone and PC software (e.g. Nokia PC Suite) over USB/serial. It carries SMS, call signaling, and other phone data.
> 
> Implication: **no A5 encryption to worry about** — this was captured from a phone's PC connection, not off the air.

---

## Finding the SMS PDU

### Step 1 — Filter to ISI traffic

```
isi
```

### Step 2 — Isolate large frames (SMS-bearing ones are bigger)

```
isi && frame.len > 100
```

Sort by the **Length** column. SMS-bearing frames stand out at ~120+ bytes.

### Step 3 — Recognise the SMS PDU signature

Open the large frame. In the **Data** field at the bottom of the dissector, look for the **SMSC header**:

```
07 91 ...
```

|Byte|Meaning|
|---|---|
|`07`|SMSC address length (7 bytes)|
|`91`|International number format|
|`...`|BCD-encoded SMSC digits (swapped nibbles)|

> [!warning] Everything before `07 91` is ISI sub-block headers — ignore it. In this capture: `00ff9c0402030201ffff0b5a` precedes the actual PDU.

### Step 4 — Extract the PDU bytes

1. Click the **Data** field in the dissector tree
2. In the **Byte Pane**, click at `07 91` and drag to the end of the frame
3. Right-click → **Copy → Hex Stream**

**Frame 87 PDU (from `07 91` onward):**

```
0791233010210068040b917120336603f800002140206165028047
c7f79b0c52bfc52c101d5d0699d9e133283d0785e764f87b6da7
956bb7f82d2c8b
```

---

## Decoding the PDU

### PDU Structure Breakdown

```
07 91 23 30 10 21 00 68   → SMSC info (international, 7 bytes)
04                         → TP-MTI: SMS-DELIVER
0b 91 71 20 33 66 03 f8   → Originating address (BCD-swapped)
00                         → TP-PID (no special protocol)
00                         → TP-DCS: 7-bit GSM alphabet (class 0)
21 40 20 61 65 02 80       → Timestamp: 2012-04-02 16:56:20 UTC
47                         → TP-UDL: 71 septets expected (= 63 bytes)
c7f79b0c...2c8b            → User Data: only 32 bytes present (TRUNCATED)
```

> [!warning] Truncated payload TP-UDL says **71 septets / 63 bytes** but only **32 bytes** are captured. This is the truncation the challenge warned about.

### Option A — Online decoder

Paste the full hex starting from `0791...` into:

- https://smspdu.benjaminerhart.com/
- https://www.diafaan.com/sms-tutorials/gsm-modem-tutorial/online-sms-pdu-decoder/

### Option B — Python (7-bit GSM unpack)

```python
data = bytes.fromhex(
    "c7f79b0c52bfc52c101d5d0699d9e133283d07"
    "85e764f87b6da7956bb7f82d2c8b"
)

buf, bits, out = 0, 0, []
for b in data:
    buf |= b << bits
    bits += 8
    while bits >= 7:
        out.append(buf & 0x7F)
        buf >>= 7
        bits -= 7

print(''.join(chr(s) for s in out))
```

---

## Flag

> [!success] Flag Partial SMS text recovered from the truncated 7-bit GSM-encoded payload.

---

## Lessons Learned

- `strings capture.pcap` is always worth running first — it surfaced `20801#` (MCC+MNC metadata for Orange France), which looked like a flag but wasn't
- ISI frames don't trigger Wireshark's `gsm_sms` dissector — you have to extract and decode the PDU manually
- The `07 91` SMSC pattern is the universal marker for an SMS PDU embedded in any protocol
- 7-bit GSM packing means the SMS text is **never visible in raw strings output** — it only decodes with proper unpacking

---

## Reproducible One-Liner Workflow

```zsh
# 1. Filter in Wireshark
# isi && frame.len > 100

# 2. Find 07 91 in Data bytes of the largest frame

# 3. Copy hex from 07 91 to end of frame

# 4. Decode
python3 -c "
data = bytes.fromhex('c7f79b0c52bfc52c101d5d0699d9e133283d0785e764f87b6da7956bb7f82d2c8b')
buf, bits, out = 0, 0, []
for b in data:
    buf |= b << bits; bits += 8
    while bits >= 7:
        out.append(buf & 0x7F); buf >>= 7; bits -= 7
print(''.join(chr(s) for s in out))
"
```

---

## References

- [GSM SMS PDU format — GSM 03.40](https://www.etsi.org/deliver/etsi_gts/03/0340/05.03.00_60/gsmts_0340v050300p.pdf)
- [Online SMS PDU decoder](https://smspdu.benjaminerhart.com/)
- [Nokia ISI protocol — osmocom wiki](https://osmocom.org/projects/osmocombb/wiki/ISI)

