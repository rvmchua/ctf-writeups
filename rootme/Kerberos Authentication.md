---
tags:
  - ctf
  - writeup
  - kerberos
  - active-directory
  - hashcat
  - wireshark
  - tshark
date: 2026-05-02
type: lab
platform: Root-Me
difficulty: easy
category: network
---
# Root-Me — Kerberos Authentication

> [!info] Challenge Statement You have been asked by Cat Corporation's SOC team to retrieve a user's password linked to a suspicious Kerberos connection.
> 
> **Flag format:** `RM{userPrincipalName:password}` _The userPrincipalName must be written in lowercase._

---
## TL;DR

The pcap contains a Kerberos authentication exchange for the user `william.dupond` in the realm `CATCORP.LOCAL`. The encrypted timestamp inside the **AS-REQ pre-authentication data** (PA-ENC-TIMESTAMP) is encrypted with a key derived from the user's password. Extract that cipher, format it as a `$krb5pa$18$...` hash, and crack it with hashcat mode **19900**.

**Final flag:** `RM{william.dupond@catcorp.local:kittycat12}`

---

## Background: Kerberos in 30 Seconds

Kerberos has 4 message types that show up in pcaps:

|Message|Purpose|What's encrypted with the user's key|
|---|---|---|
|**AS-REQ** (msg type 10)|"Hi KDC, I'd like a TGT"|The `PA-ENC-TIMESTAMP` if pre-auth is enabled — **crackable**|
|**AS-REP** (msg type 11)|KDC returns the TGT|Encrypted with user's key only if pre-auth is **disabled** (AS-REP roasting)|
|**TGS-REQ** (msg type 12)|"Hi KDC, give me a service ticket"|Encrypted with TGT session key|
|**TGS-REP** (msg type 13)|KDC returns service ticket|Encrypted with the **service account's** key (Kerberoasting)|

> [!tip] Key insight In any Kerberos pcap, **AS-REQ pre-auth data is the easiest crackable artifact**. It's encrypted directly with the user's password key. Always check there first before going down the Kerberoasting path.

---
## Step 1: Inventory the Pcap

Open the file in Wireshark with the filter `kerberos`, or use `tshark` to list message types and encryption types:

```zsh
# What Kerberos messages exist?
tshark -r kerberos_auth.pcapng -Y "kerberos" \
  -T fields -e kerberos.msg_type | sort | uniq -c

# What encryption types are used?
tshark -r kerberos_auth.pcapng -Y "kerberos" \
  -T fields -e kerberos.msg_type -e kerberos.etype
```

**Result:**
```
2 10   (AS-REQ)
1 11   (AS-REP)
1 12,14 (TGS-REQ + AP-REQ)
1 13   (TGS-REP)
1 14   (AP-REP)
1 30   (KRB-ERROR)
```

Almost everything uses **etype 18 = AES256-CTS-HMAC-SHA1-96**.

> [!note] What the two AS-REQs mean The first AS-REQ has no pre-auth → KDC responds with `KRB-ERROR` demanding pre-auth. The client retries with a `PA-ENC-TIMESTAMP` in the second AS-REQ. **That second one is our target.**

---
## Step 2: A Wrong Turn (Worth Documenting)

My first instinct was Kerberoasting the TGS-REP. I extracted the cipher from message type 13:

```zsh
tshark -r kerberos_auth.pcapng -Y "kerberos.msg_type == 13" \
  -T fields \
  -e kerberos.CNameString \
  -e kerberos.realm \
  -e kerberos.SNameString \
  -e kerberos.cipher
```

Output: `william.dupond` requesting `cifs/DC01.catcorp.local`. I formatted it as `$krb5tgs$18$...` and ran hashcat mode **19700** with rockyou. After 20+ minutes — nothing.

> [!warning] Why this failed The TGS-REP for `cifs/DC01.catcorp.local` is encrypted with the **DC01$ machine account's** key. Machine account passwords are random ~120-character strings auto-rotated by the DC. **Uncrackable with any wordlist.**
> 
> **Rule of thumb:** Service tickets for SPNs that look like `host/...`, `cifs/...`, `ldap/...` on a domain controller are machine accounts. Skip them. Look for SPNs registered to _user_ service accounts (e.g. `MSSQLSvc/...`, `HTTP/...`).

---
## Step 3: The Right Target - AS-REQ PA-ENC-TIMESTAMP

The interesting packet is **AS-REQ #51** (the second AS-REQ), which contains `PA-DATA → PA-ENC-TIMESTAMP`. This timestamp is encrypted with a key **derived from the user's password** — so cracking it = cracking the password.

### Extract via Wireshark (GUI)

1. Filter: `kerberos.msg_type == 10`
2. Pick the AS-REQ that has padata (the second one)
3. Expand: `Kerberos → as-req → padata → PA-ENC-TIMESTAMP → cipher`
4. Right-click → Copy → Value

### Extract via tshark (CLI)
```zsh
tshark -r kerberos_auth.pcapng \
  -Y "kerberos.msg_type == 10 && kerberos.padata_type == 2" \
  -T fields \
  -e kerberos.CNameString \
  -e kerberos.realm \
  -e kerberos.cipher
```

**Extracted values:**

|Field|Value|
|---|---|
|Cname|`william.dupond`|
|Realm|`CATCORP.LOCAL`|
|Etype|`18` (AES256)|
|Cipher|`fc8bbe22b2c967b222ed73dd7616ea71b2ae0c1b0c3688bfff7fecffdebd4054471350cb6e36d3b55ba3420be6c0210b2d978d3f51d1eb4f`|

---

## Step 4: Format the Hash for Hashcat

From `hashcat --help`, Kerberos etype 18 has three modes:
```
19700 | Kerberos 5, etype 18, TGS-REP   | Kerberoasting
19900 | Kerberos 5, etype 18, Pre-Auth  | ← what we want
28900 | Kerberos 5, etype 18, DB        | NTDS dump
```

**Format for mode 19900:**
```
$krb5pa$18$<username>$<REALM>$<cipher_hex>
```

Build the hash file:
```zsh
echo '$krb5pa$18$william.dupond$CATCORP.LOCAL$fc8bbe22b2c967b222ed73dd7616ea71b2ae0c1b0c3688bfff7fecffdebd4054471350cb6e36d3b55ba3420be6c0210b2d978d3f51d1eb4f' > preauth.txt
```

---

## Step 5 — Crack with Hashcat
```zsh
hashcat -m 19900 -a 0 preauth.txt /usr/share/wordlists/rockyou.txt
```

|Flag|Meaning|
|---|---|
|`-m 19900`|Hash mode: Kerberos 5 etype 18 Pre-Auth|
|`-a 0`|Attack mode: dictionary|
|`preauth.txt`|The hash file|
|`rockyou.txt`|Wordlist|

> [!note] Performance note AES256 Kerberos cracks at ~10 KH/s on an i7-4790 CPU — rockyou (~14M passwords) takes ~20–25 minutes. On a decent GPU you'd be done in under a minute. CPU was hot at 97 °C; if running long jobs, use `-w 1` to reduce workload, or run on a VPS.

After cracking:
```zsh
hashcat -m 19900 preauth.txt --show
```

**Output:**
```
$krb5pa$18$william.dupond$CATCORP.LOCAL$fc8bbe22b2c967b222ed73dd7616ea71b2ae0c1b0c3688bfff7fecffdebd4054471350cb6e36d3b55ba3420be6c0210b2d978d3f51d1eb4f:kittycat12
```

The cracked potfile lives at:
```
~/.local/share/hashcat/hashcat.potfile
```

---

## Step 6: Build the Flag

The flag format is `RM{userPrincipalName:password}`. A **UPN** is `user@domain` (not just the username), all lowercase per the challenge instructions:

- userPrincipalName: `william.dupond@catcorp.local`
- password: `kittycat12`

```
RM{william.dupond@catcorp.local:kittycat12}
```

> [!warning] Don't get tripped up by the format My first submission was `RM{william.dupond:kittycat12}` — rejected. A UPN includes the realm. Always check whether the challenge wants the SAM account name (`william.dupond`), the UPN (`william.dupond@catcorp.local`), or the DN (`CN=William Dupond,OU=Users,DC=catcorp,DC=local`).

---
## Tools Used

- **Wireshark** + **tshark** — pcap analysis, Kerberos packet decoding
- **hashcat** v6.2.6 — offline password cracking (mode 19900)
- **rockyou.txt** — standard CTF wordlist (`/usr/share/wordlists/rockyou.txt`)

Install on Debian Trixie:

```zsh
sudo apt install wireshark tshark hashcat wordlists
```

---
## Lessons Learned

1. **Always inventory the pcap first.** Use `tshark` to count message types and check etypes before picking an attack path.
2. **PA-ENC-TIMESTAMP > TGS-REP for user passwords.** Pre-auth data targets the _user's_ key directly. TGS-REPs target _service account_ keys, which for machine accounts (DC$, computer accounts) are uncrackable.
3. **Hashcat Kerberos mode cheat sheet:**
    - `13100` → TGS-REP RC4 (etype 23)
    - `18200` → AS-REP RC4 (etype 23) — AS-REP roasting
    - `19600` → TGS-REP AES128 (etype 17)
    - `19700` → TGS-REP AES256 (etype 18)
    - `19800` → AS-REQ Pre-Auth AES128 (etype 17)
    - `19900` → AS-REQ Pre-Auth AES256 (etype 18)
4. **Read the flag format carefully.** UPN ≠ username.
5. **Misdirection is real.** The challenge intro says "WOOF WOOF WOOF" but the company is Cat Corporation — the password was `kittycat12`. Don't bias your wordlist before cracking.

---
## Reproducible One-Liner (for future me)

```zsh
# 1. Extract the AS-REQ pre-auth cipher
CIPHER=$(tshark -r kerberos_auth.pcapng \
  -Y "kerberos.msg_type == 10 && kerberos.padata_type == 2" \
  -T fields -e kerberos.cipher | head -n1)

# 2. Build the hash
echo "\$krb5pa\$18\$william.dupond\$CATCORP.LOCAL\$${CIPHER}" > preauth.txt

# 3. Crack
hashcat -m 19900 -a 0 preauth.txt /usr/share/wordlists/rockyou.txt

# 4. Show result
hashcat -m 19900 preauth.txt --show
```

---

## References

- [Hack'n'Do — Kerberos deep-dive](https://beta.hackndo.com/kerberos/)
- [Hashcat example hashes](https://hashcat.net/wiki/doku.php?id=example_hashes)
- [Impacket](https://github.com/fortra/impacket) — for live AD pentesting (`GetNPUsers.py`, `GetUserSPNs.py`)

