---
tags: [ctf, root-me, ldap, networking]
date: 2026-04-25
type: lab
platform: Root-Me
---

This documentation summarizes our investigation into the **Root-Me LDAP and DNS challenges**, alongside the analysis of the **SIP/Asterisk logs**.

---

## 1. SIP Log Analysis (`172.25.105.3`)

We analyzed a sequence of VoIP messages indicating an interaction with an **Asterisk PBX** server.

- **Source IP:** `172.25.105.3` | **Target IP:** `172.25.105.40`
    
- **Workflow:** `REGISTER` → `INVITE` → `BYE`.
    
- **Critical Finding:** The presence of `"PLAIN"1234` in the logs suggests a successful authentication using a weak, plaintext password.
    
- **Intent:** This pattern is typical of **SIP Enumeration** or an unauthorized attempt to place calls (toll fraud).
    

---

## 2. DNS Investigation (`dig`)

We queried the Root-Me DNS server to find entry points for the LDAP challenge.

- **Command:** `dig @212.129.38.224 -p 54011 ch11.challenge01.root-me.org`
    
- **Key Findings:**
    
    - **A Record:** Resolves to `127.0.0.1` (localhost hint).
        
    - **Authoritative Answer (`aa`):** The server is the primary source for this zone.
        
    - **Recursion:** Not available, meaning the server only answers for its specific domain.
        

---

## 3. LDAP Discovery (`ldapsearch`)

We performed a deep dive into the LDAP server at `challenge01.root-me.org:54013`.

### Technical Configuration (Root DSE)

By querying the Root DSE with operational attributes (`+`), we identified the server's capabilities:

- **Naming Context:** `dc=challenge01,dc=root-me,dc=org`
    
- **SASL Mechanisms:** Supports `DIGEST-MD5`, `NTLM`, and `CRAM-MD5`.
    
- **Extensions:** Supports `STARTTLS` and `WhoAmI`.
    

### Schema Vulnerability

We discovered a custom object class added to the directory:

- **Class:** `cleartext-password`
    
- **Attribute:** `password` (explicitly described as "Password in cleartext").
    
- **Security Context:** This is a significant misconfiguration, as LDAP typically hashes credentials using `userPassword`.
    

### Access Controls (ACLs)

- **Anonymous Bind:** Allowed for the Root DSE but returns **Result 50 (Insufficient Access)** for the main data branch.
    
- **Unauthenticated Bind:** Attempting to bind with a specific DN but no password returns **Result 53 (Unwilling to perform)**.
    

---

## 4. Operational Commands Reference

The following table lists the commands used during this session on your Debian system:

|Tool|Purpose|Command Example|
|---|---|---|
|**dig**|Custom port DNS query|`dig @<IP> -p 54011 <Domain> ANY`|
|**ldapsearch**|Root DSE query|`ldapsearch -H ldap://<IP>:<Port> -x -s base -b "" +`|
|**ldapsearch**|Schema dump|`ldapsearch -H <URI> -x -s base -b "cn=subschema" objectClasses`|
|**ldapwhoami**|Check current auth|`ldapwhoami -H <URI> -x`|
|**nc**|Port connectivity|`nc -zv <IP> <Port>`|

---

