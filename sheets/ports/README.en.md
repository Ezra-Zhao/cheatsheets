# Ports Cheatsheet (English)

A port is a door number that a program listens on. An open port is not a problem by itself — a **forgotten, unlocked** one is.

Twelve doors attackers knock on first: what each one does, and what really happened when it was left open.

| Port | Service | In one line | A real incident |
|---|---|---|---|
| 22 | SSH | The front door for remote shell access | **2024 · XZ Utils backdoor** — a backdoor planted in a common compression library targeted SSH logins; CISA issued an emergency advisory (CVE-2024-3094) |
| 23 | Telnet | The oldest remote login; credentials travel in cleartext | **2016 · Mirai botnet** — factory default passwords on cameras and routers were swept into a giant botnet (FBI) |
| 3389 | RDP | Brings a Windows desktop to you remotely | **2019 · BlueKeep** — unpatched RDP could be taken over before login; CISA and NSA issued a joint warning (CVE-2019-0708) |
| 21 | FTP | The old file-transfer channel; cleartext credentials | **2011 · vsftpd backdoor** — the 2.3.4 tarball served by the official site for three days contained a backdoor that opened a shell port (CVE-2011-2523) |
| 445 | SMB | Windows file sharing | **2017 · WannaCry** — a ransomware worm spread through SMB, hitting 200,000+ computers in 150+ countries within days (CISA) |
| 80 · 443 | HTTP / HTTPS | The front door of every website; risk usually lives in the app behind it | **2014 · Heartbleed** — a flaw in OpenSSL let attackers read keys and data from server memory; the world rotated certificates (CVE-2014-0160) |
| 3306 | MySQL | The database behind countless member and order systems | **2020 · PLEASE_READ_ME** — weak-password MySQL servers on the public internet: 83,000 servers breached, 250,000 databases stolen and listed for sale (Guardicore) |
| 6379 | Redis | A very fast in-memory database; no password by default | **2023 · P2PInfect worm** — spread through unprotected Redis; researchers counted 307,000+ publicly reachable Redis systems (Unit 42) |
| 27017 | MongoDB | Document database; old versions required no authentication by default | **2017 · MongoDB ransom wave** — 28,000+ password-less databases wiped and ransomed within two weeks (GDI Foundation researchers' public tally) |
| 9200 | Elasticsearch | Search database; when open, anyone can read and write | **2020 · "Meow" attacks** — an automated wiper deleted nearly 4,000 unsecured databases in days, no ransom note (disclosed by a Comparitech researcher) |
| 1434 (UDP) | SQL Server Resolution Service | Microsoft's database locator service, common on older systems | **2003 · Slammer worm** — 376 bytes; infected ~75,000 servers within 10 minutes and slowed the global internet (CAIDA) |
| 7547 | TR-069 | The channel your ISP uses to manage your home router | **2016 · Deutsche Telekom outage** — a Mirai variant knocked ~900,000 routers offline (Deutsche Telekom) |

## Four rules for keeping the doors

1. **Don't open what you don't need.** Shut unused services; bind databases to internal addresses only.
2. **Remote admin goes through a gatekeeper.** Reach management ports via VPN or a jump host, never directly from the public internet.
3. **Change every default password.** Add multi-factor authentication; prefer keys over passwords.
4. **Patch.** For most incidents above, the patch existed before the damage — nobody had applied it.

## Check your own machine

```bash
# Linux: list listening TCP ports
ss -tlnp

# macOS / Linux: listening ports and their programs
lsof -i -P -n | grep LISTEN
```

Sources: CISA · FBI · NSA · CVE.org · Guardicore Labs · Unit 42 (Palo Alto Networks) · CAIDA · GDI Foundation · Comparitech · Deutsche Telekom. Defensive education only; no attack instructions.

Author: Joyful Engineer · PMP

MIT © 2026 Guangyi Zhao
