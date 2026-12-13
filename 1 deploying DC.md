deploying domain controller


| Machine | Role | Static IPv4 | Subnet Mask | Default Gateway | Preferred DNS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Windows Server | Domain Controller / DNS | 192.168.10.1 | 255.255.255.0 | 192.168.10.1 | 192.168.10.1 |
| Windows 10 Pro | Domain Client | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 | 192.168.10.1 |
| Kali Linux | Network / Attacker Host | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 | 192.168.10.1 |



1.Rename the Server: Windows Server -

2.Set a Static IPv4 Address and Self-Pointing DNS:

3.Install AD DS and DNS Server Roles:Server Manager.Open Server Manager and click Add roles and features. Click Next until you reach Server Roles, then check both Active Directory Domain Services and DNS Server (click Add Features on each pop-up prompt). Click Next through the remaining screens, click Install, and click Close once installation finishes.Verification: Installation succeeds with no errors, and a yellow warning triangle appears on the notification flag at the top of Server Manager.


# Deploying a Domain Controller (Lab 1)

**Network (Host-Only | Domain: `surya.com` | Mask: `255.255.255.0` | GW & DNS: `192.168.10.1`)**
- **DC (Windows Server):** `192.168.10.1`
- **Client (Windows 10 Pro):** `192.168.10.2`
- **Attacker (Kali Linux):** `192.168.10.3`

## 1. Windows Server (DC Prep)
Rename Server & Reboot > `ncpa.cpl` > Adapter Properties > Disable IPv6 > Set IPv4 (`192.168.10.1`), GW (`192.168.10.1`), DNS (`192.168.10.1`) > Server Manager > Add Roles and Features > Select **AD DS** & **DNS** > Install > Close

## 2. Promote to Domain Controller
Server Manager > Notification Flag > Promote this server to a domain controller > Add a new forest (`surya.com`) > Keep **DNS** & **GC** checked > Set DSRM Password > Next (ignore DNS delegation warning) > Verify NetBIOS & default paths > Prerequisites Check > Install (Auto-reboot)

## 3. Join Windows 10 Pro to Domain
`Win + R` > `ncpa.cpl` > Adapter Properties > Disable IPv6 > Set IPv4 (`192.168.10.2`), GW (`192.168.10.1`), Preferred DNS (`192.168.10.1`) > `Win + R` > `sysdm.cpl` > Change > Set PC Name & Domain (`surya.com`) > Enter `SURYA\Administrator` creds > Restart

## 4. Add Kali Linux to Network
Network Manager > Wired Connection 1 Settings > Disable IPv6 > IPv4 Manual (`192.168.10.3/24`, GW `192.168.10.1`, DNS `192.168.10.1`) > Save > Toggle Wired Connection Off/On

## 5. Verify & Snapshot
Login as `SURYA\Administrator` > Check ADUC & DNS Forward Lookup Zone > Run `netdom query fsmo` (DC) > `ping` all IPs & `ping name.com` > Shut down VMs & take baseline snapshots
