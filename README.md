# IT Help Desk Home Lab

**Status:** Phase 1–2 complete, Phase 3 next

## Goal

Build a small Active Directory environment and practise common IT help desk tasks.

## Lab setup

```mermaid
flowchart LR
    DC["DC01<br>Windows Server 2022<br>AD DS + DNS<br>192.168.10.10"] --- NET(("labnet<br>Internal Network")) --- CL["CL01<br>Windows 11 Enterprise<br>192.168.10.20"]
```

| Item | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain | `lab.local` |
| Server VM | 4 GB RAM, 2 CPUs, 50 GB disk |
| Network | VirtualBox Internal Network (`labnet`) |
| Subnet mask | `255.255.255.0` |

## Phase 1: Server and domain (complete)

### 1. Created the server VM
![Server VM settings](01-VM Created.png)

### 2. Installed Windows Server 2022 (Desktop Experience)
![Server Manager after installation](02-server-installed.png)

### 3. Named the server DC01 and set a static IP
The server points to itself for DNS, because it hosts DNS for the domain.

![ipconfig output on DC01](03-static-ip.png)

### 4. Installed AD DS and DNS and created the domain
![AD DS and DNS roles in Server Manager](04-domain-created.png)

### 5. Organised the directory
I created a `Company` organisational unit with `Users`, `Groups` and `Workstations` inside it.

![Company organisational units](05-company-added.png)

## Phase 2: Windows 11 client (complete)

### 6. Tested the client's connection and DNS
`ping` confirmed CL01 can reach the server, and `nslookup` confirmed it can resolve `lab.local`.

![ping and nslookup from CL01](06-client-ip-ping.png)

### 7. Joined CL01 to the domain
![CL01 joined to lab.local](07-domain-joined.png)

### 8. Signed in as a domain user
![whoami showing lab\asmith](08-domain-user-login.png)

### 9. Placed CL01 in the Workstations OU
![CL01 in the Workstations OU](09-ad-workstations-ou.png)

## Known issues

- **`nslookup` timeout message:** it shows "DNS request timed out" and "Server: UnKnown" before resolving correctly. A missing reverse lookup zone is the likely cause, which I still need to check.
- **Client evaluation licence:** CL01 shows as expired. I need to activate or rearm it.

## What I learned

- A domain controller needs a static IP, and here it uses its own address for DNS.
- A client needs to use the domain's DNS server to find and join the domain.
- `ping` tests whether a machine is reachable, while `nslookup` tests name resolution.
- `whoami` confirms whether I am signed in with a domain account.

## Next steps

**Phase 3: access, policies and support tickets**

- Shared folder with group-based permissions
- Mapped drive through Group Policy
- Account lockout policy
- Practice tickets: password reset, locked account and DNS fault
