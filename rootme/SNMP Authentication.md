---
tags: [ctf, root-me, snmp, networking, john-the-ripper]
date: 2026-05-05
type: lab
platform: Root-Me
difficulty: medium
category: network
---

# Root-Me — SNMP Authentication

> [!info] Challenge Statement A capture of SNMP traffic was provided. Recover the password of the SNMPv3 user using the dictionary supplied with the challenge.

**Files provided:**

- `ch16.pcap` — the capture
- `dictionary.txt` — wordlist for cracking

---

## TL;DR

The pcap contains an SNMPv3 authenticated session using HMAC-MD5-96 (USM). Each authenticated message carries an `msgAuthenticationParameters` field — a 12-byte HMAC computed over the whole message using a key derived from the user's password and the engine ID. Extract those packets in JtR's `$SNMPv3$` format with `network2john.lua`, run John against the dictionary, and the password falls out.

**Password:** `4dm1n`

---

## Initial Recon

### Confirm it's SNMPv3 and inspect the auth fields

```bash
tshark -r ch16.pcap -Y snmp -T fields \
  -e snmp.msgAuthoritativeEngineID \
  -e snmp.msgUserName \
  -e snmp.msgAuthenticationParameters \
  -e frame.number
```

Output:

```
<MISSING>		<MISSING>	1
80001f8880e9bd0c1d12667a5100000000		<MISSING>	2
80001f8880e9bd0c1d12667a5100000000	user	b92621f4a93d1bf9738cd5bd	3
80001f8880e9bd0c1d12667a5100000000	user	09445f87770f575221331c7c	4
80001f8880e9bd0c1d12667a5100000000	user	cfdc4525f88882a4ac0a366a	5
80001f8880e9bd0c1d12667a5100000000	user	70d7880b4f31cc4d19a07dcd	6
```

Frames 1–2 are the engine discovery handshake (no auth params yet). Frames 3–6 are the authenticated requests — these are what we crack. We have:

- **Engine ID:** `80001f8880e9bd0c1d12667a5100000000`
- **Username:** `user`
- **Auth params:** 12 bytes (96 bits) — that's HMAC-MD5-96 or HMAC-SHA1-96 truncated output

> [!note] Why the dictionary matters SNMPv3 USM derives the localized auth key from `password → engineID`. There's no way back to the password without guessing — so a wordlist-driven offline crack is the only path.

---

## The Wrong Path (so you don't waste time)

I tried two routes that don't work cleanly and want to flag them:

> [!warning] Dead end #1 — `pcap2john.py` The `pcap2john.py` script in `john/run/` outputs hashes in **hashcat mode 25100 format**, not John's native `$SNMPv3$` format. The two are not interchangeable.
> 
> ```
> $SNMPv3$1$<engineID>$<username>$<authparam>$<packet_hex>   # hashcat 25100
> $SNMPv3$1$<N>$<packet_hex>$<engineID>$<authparam>          # JtR native
> ```

> [!warning] Dead end #2 — feeding hashcat 25100 directly Hashcat throws `Token length exception` because the SNMPv3 packet hex from this pcap exceeds the kernel's input buffer for mode 25100. Worth noting if you ever see that error — it's not always a malformed hash.

The clean path is John + `network2john.lua`.

---

## The Right Path

### Step 1 — Build John the Ripper jumbo from source

The Debian package (`apt install john`) ships only a stripped-down John without the SNMP format or the network extraction script. Build the jumbo branch:

```bash
sudo apt install git build-essential libssl-dev libbz2-dev libgmp-dev libpcap-dev libnss3-dev
cd ~/Downloads
git clone https://github.com/openwall/john -b bleeding-jumbo
cd john/src
./configure && make -sj8
```

Binary lands at `~/Downloads/john/run/john`. Verify SNMP support:

```bash
~/Downloads/john/run/john --list=formats | grep -i snmp
# → Snefru-256, LastPass, SNMP, solarwinds, ...
```

### Step 2 — Extract the hash with `network2john.lua`

Jumbo ships a Wireshark Lua dissector that walks the pcap, zeroes out each `msgAuthenticationParameters` field in the wholeMsg, and emits a JtR-formatted hash per authenticated frame:

```bash
tshark -q -Xlua_script:$HOME/Downloads/john/run/network2john.lua \
  -r ch16.pcap > hash.txt
cat hash.txt
```

Each line will be of the form:

```
<frame#>:$SNMPv3$1$<algo>$<wholeMsg_with_zeroed_authparam>$<engineID>$<authparam>
```

### Step 3 — Crack with the supplied dictionary

```bash
~/Downloads/john/run/john --wordlist=dictionary.txt hash.txt
~/Downloads/john/run/john --show hash.txt
```

Result: `4dm1n`

---

## Why This Works (the protocol detail)

SNMPv3 USM authentication — RFC 3414 — does the following on the sender:

1. Take the user's password.
2. Hash it through 1MB of expansion (`Ku = MD5(password repeated to 1MB)` for HMAC-MD5).
3. Localize it to the agent: `Kul = MD5(Ku || engineID || Ku)`.
4. Compute `HMAC-MD5(Kul, wholeMsg)` where `wholeMsg` has `msgAuthenticationParameters` zeroed.
5. Truncate to the leftmost 96 bits → that's `msgAuthenticationParameters`.

To crack, John reverses step 4: for each candidate password from the wordlist, derive `Kul` against the engine ID, recompute the HMAC over the zeroed packet, compare to the captured auth param. Match → password found.

The 1MB expansion is what makes this slow per-guess. A small dictionary (like Root-Me's) is fine; rockyou-scale would take a while.

---

## Tools Used

|Tool|Purpose|
|---|---|
|`tshark`|Inspect SNMP fields and run the Lua extraction script|
|`network2john.lua`|Convert pcap auth packets into JtR `$SNMPv3$` format|
|`john` (jumbo)|Offline dictionary attack against HMAC-MD5/SHA1-96 USM|

---

## Lessons Learned

- **`pcap2john.py` ≠ all-pcap support.** It explicitly disclaims SIPdump, vncpcap2john, wpapcap2john functionality. SNMPv3 hashes go through `network2john.lua` instead.
- **JtR ≠ Hashcat formats are interchangeable.** Hashcat mode 25100 and John's `SNMP` format both call themselves `$SNMPv3$1$...` but have different field orderings. Always check which tool the converter targets.
- **Debian's `john` package is gimped.** For any non-trivial format (SNMP, Kerberos pre-auth, network protocols, modern crypto containers), build jumbo from source.
- **Root-Me network challenges reward protocol literacy over scripting.** Reading RFC 3414's USM section once makes the whole crack pipeline obvious instead of magical.

---

