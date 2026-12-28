# IT Help Desk Home Lab

**Status:** Phase 1–3 complete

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
![Server VM settings](01-VM_Created.png)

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

## Phase 3: Access, policies and account support (complete)

### 10. Created a security group
I created the `Staff-Share` group and added Alice Smith (`asmith`) as a member.

![Staff-Share group members](10-ad-security-group.png)

### 11. Set folder permissions
I gave `Staff-Share` Modify access to `C:\CompanyShare` on DC01 and removed the general `Users` group, so access is limited to `Staff-Share`, administrators and system accounts.

![CompanyShare security permissions](11-shared-folder-permissions.png)

### 12. Mapped the share with Group Policy
The `Map-CompanyShare-Drive` policy maps `\\DC01\CompanyShare` as drive Z:.

![Drive map in Group Policy](12-gpo-drive-map.png)

### 13. Confirmed the drive on CL01
![Company Share mapped as Z: on CL01](13-mapped-drive-cl01.png)

### 14. Set an account lockout policy
In the Default Domain Policy, an account locks after 3 invalid attempts for 30 minutes.

![Account lockout policy](14-lockout-policy-gpo.png)

### 15. Tested the folder permissions
A user outside `Staff-Share` was denied access to the share.

![Access denied to CompanyShare](17-access-denied.png)

## Support ticket 1: locked account

**Problem:** Alice Smith could not sign in to CL01. The screen said the account was locked out. I triggered this on purpose to practise.

![Locked out message on CL01](15-account-locked-out.png)

**Cause:** too many wrong password attempts under the lockout policy.

**Fix:** in Active Directory Users and Computers, I opened her account and ticked **Unlock account**.

![Unlocking the account](16-account-unlocked-aduc.png)

## Support ticket 2: password reset

**Problem:** Bob Jones needed a new password (practice scenario).

**Fix:** I reset it in Active Directory Users and Computers and ticked **User must change password at next logon**, so only he knows his final password.

![Reset password window](18-password-reset-aduc.png)
![Password changed confirmation](19-password-changed-confirmation.png)

**Check:** at sign-in, CL01 asked him to change the password.

![Password change required at sign-in](20-password-reset.png)

## Support ticket 3: DNS fault

**Problem:** CL01 could not resolve `lab.local`. I caused this on purpose.

![nslookup timing out](21-dns-fault.png)

**Cause:** `nslookup` showed the client using DNS server `192.168.10.99` instead of the domain controller.

**Fix:** I set the DNS server back to `192.168.10.10`.

**Check:** `nslookup lab.local` resolved again.

![nslookup working after the fix](22-dns-restored.png)

## Known issues

- **`nslookup` timeout message:** it shows "DNS request timed out" and "Server: UnKnown" before resolving correctly. A missing reverse lookup zone is the likely cause, which I still need to check.
- **Client evaluation licence:** CL01 shows as expired. I need to activate or rearm it.

## What I learned

- A domain controller needs a static IP, and here it uses its own address for DNS.
- A client needs to use the domain's DNS server to find and join the domain.
- `ping` tests whether a machine is reachable, while `nslookup` tests name resolution.
- `whoami` confirms whether I am signed in with a domain account.
- Giving access to a group is easier to manage than giving it to individual users.
- Group Policy can map drives and set account lockout rules centrally.
- Permissions should be tested with a user who should not have access.
- Checking which DNS server a client is using is a quick step when a domain name will not resolve.

## Next steps

- Add a DNS reverse lookup zone
- Practice ticket: missing mapped drive
