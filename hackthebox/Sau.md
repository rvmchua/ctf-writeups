---
tags: [ctf, htb, web, ssrf]
date: 2026-04-13
type: lab
platform: HTB
difficulty: easy
---

IP Address: 10.129.211.196

# Recon
``` shell
PORT      STATE    SERVICE REASON         VERSION
22/tcp    open     ssh     syn-ack ttl 63 OpenSSH 8.2p1 Ubuntu 4ubuntu0.7 (Ubuntu Linux; protocol 2.0)
... cut ...
80/tcp    filtered http    no-response
8338/tcp  filtered unknown no-response
55555/tcp open     unknown syn-ack ttl 63
| fingerprint-strings: 
|   FourOhFourRequest: 
|     HTTP/1.0 400 Bad Request
|     Content-Type: text/plain; charset=utf-8
|     X-Content-Type-Options: nosniff
|     Date: Mon, 13 Apr 2026 05:37:30 GMT
|     Content-Length: 75
|     invalid basket name; the name does not match pattern: ^[wd-_\.]{1,250}$
|   GenericLines, Help, Kerberos, LDAPSearchReq, LPDString, RTSPRequest, SSLSessionReq, TLSSessionReq, TerminalServerCookie: 
|     HTTP/1.1 400 Bad Request
|     Content-Type: text/plain; charset=utf-8
|     Connection: close
|     Request
|   GetRequest: 
|     HTTP/1.0 302 Found
|     Content-Type: text/html; charset=utf-8
|     Location: /web
|     Date: Mon, 13 Apr 2026 05:37:05 GMT
|     Content-Length: 27
|     href="/web">Found</a>.
|   HTTPOptions: 
|     HTTP/1.0 200 OK
|     Allow: GET, OPTIONS
|     Date: Mon, 13 Apr 2026 05:37:05 GMT
|_    Content-Length: 0
... cut ...
```

1. Which is the highest open TCP port on the target machine? Ans: 55555

Upon check port 55555, a web page can be seen:

2. What is the name of the open source software that the application on 55555 is "powered by"? Ans: request-baskets
3. What is the version of request-baskets running on Sau? Ans: 1.2.1

On searching Gemini, this has appeared of possible vulnerability:

4. What is the 2023 CVE ID for a Server-Side Request Forgery (SSRF) in this version of request-baskets? Ans: CVE-2023-27163