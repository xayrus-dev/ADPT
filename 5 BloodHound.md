# Domain Enumeration using BloodHound (Assignment 5)

**Lab Setup (Domain: `name.com` | Host-Only after downloads)**
- **DC (Windows Server):** `192.168.10.1` *(Domain Admin)*
- **Client (Windows 10):** `192.168.10.2` *(Domain Admin)*
- **Attacker (Kali Linux):** `192.168.10.3`

**Exam Key Points:** **BadBlood** populates an empty AD with random users, groups, computers & vulnerable ACLs > **SharpHound** collects AD data into a `.zip` > **BloodHound** (Docker/Neo4j) maps privilege escalation paths via Cypher queries.

## 1. Populate AD with BadBlood (Windows Server — Domain Admin)
Connect to Internet > Install Git > 
```
PowerShell: `New-Item -ItemType Directory -Path "C:\Tools" -Force` 
> `cd C:\Tools` 
> `git clone https://github.com/davidprowe/BadBlood.git` 
> `cd C:\Tools\BadBlood` > Verify: here you should see `Invoke-BadBlood.ps1` 
```

Switch to **Host-Only** > Take VM Snapshot 
```
Execution:
> `Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process -Force` 
```
```
Launch:
> `.\Invoke-BadBlood.ps1`

>.\Invoke-BadBlood.ps1 -UserCount 100 -GroupCount 30 -ComputerCount 10
> Type `badblood`
```
## 2. Deploy BloodHound (Kali Linux)
Connect to Internet 
```
Install Docker:
> `sudo apt update` 
> `sudo apt install -y docker.io docker-compose` 
> `sudo systemctl enable --now docker` 
```
```
New Tab:
> `mkdir -p /bloodhound` 
> `cd /bloodhound` 
> `curl -L https://ghst.ly/getbhce -o docker-compose.yml` 
```
```
Deploy Container:
> `sudo docker compose up -d` *(if error: `sudo docker compose down -v` & retry)* 
```
```
Get initial password: 
> `sudo docker compose logs bloodhound | grep -i "Initial Password Set To:"` 
```
>>>> Switch to **Host-Only**

## 3. Stage SharpHound (Kali Linux)
```
Browser > `http://localhost:8080/ui/login` 
> Login (`admin` + retrieved password) 
> **Download Collectors** > Download & extract **SharpHound** 
> Copy `SharpHound.exe` to `/var/www/html/drop/` 
Apache server > `sudo systemctl start apache2`
```
## 4. Collect AD Data (Windows 10 — Domain Admin)
```
Browser > `http://192.168.10.3/drop/` > Download `SharpHound.exe` 
CMD/PowerShell > `cd Downloads` > `dir` 
Run> `.\SharpHound.exe --CollectionMethods All --Domain name.com --ZipFileName BadBlood_data.zip`
```
## 5. Analyze Attack Paths (Kali Linux)
Transfer `BadBlood_data.zip` to Kali 

> BloodHound GUI > **Quick Upload** (drop `.zip`) 

> **SPECTEROPS** > **Query Library** > Review mapped vulnerabilities
