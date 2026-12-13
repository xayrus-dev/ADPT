# Domain Enumeration using BloodHound

**Lab Setup (Domain: `surya.com` | Internet for setup > Host-Only for execution)**
- **DC (Windows Server):** `192.168.10.1` *(Domain Admin + Schema privileges)*
- **Client (Windows 10):** `192.168.10.2` *(Domain Admin)*
- **Attacker (Kali Linux):** `192.168.10.3`

**Exam Key Points:** **BadBlood** populates AD with random users, groups, computers & weak ACLs *(default: 2500/500/100)* > **SharpHound** collects AD data into a `.zip` > **BloodHound CE** (Docker `6/6` containers) maps privilege escalation paths using **Cypher** queries.

## 1. Populate AD with BadBlood (Windows Server — Domain Admin)
Connect to Internet > Install Git > PowerShell: `New-Item -ItemType Directory -Path "C:\Tools" -Force` > `cd C:\Tools` > `git clone https://github.com/davidprowe/BadBlood.git` > `cd C:\Tools\BadBlood` > Verify: `Get-ChildItem C:\Tools\BadBlood` *(see `Invoke-BadBlood.ps1`)* > Switch to **Host-Only** (`surya.com`) > **Take VM Snapshot** > `Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process -Force` > Run `.\Invoke-BadBlood.ps1` *(smaller lab: `.\Invoke-BadBlood.ps1 -UserCount 100 -GroupCount 30 -ComputerCount 10`)* > Type `badblood`

## 2. Deploy BloodHound CE (Kali Linux)
Connect to Internet > `sudo apt update` > `sudo apt install -y docker.io docker-compose-plugin` > *(Optional)* `sudo systemctl enable --now docker` > `mkdir -p /bloodhound` > `cd /bloodhound` > `curl -L https://ghst.ly/getbhce -o docker-compose.yml` > Verify: `ls -l` > `sudo docker compose up -d` *(must show **Running 6/6**; if error: `sudo docker compose down -v` > re-run `up -d`)* > Get password: `sudo docker compose logs bloodhound | grep -i "Initial Password Set To:"` > Auto-restart containers: `sudo docker update --restart unless-stopped $(sudo docker ps -a -q)` > Switch to **Host-Only** (`surya.com`)

## 3. Stage SharpHound (Kali Linux)
Browser > `http://localhost:8080/ui/login` > Login (`admin` + initial password) > **Download Collectors** > Download & extract **SharpHound** (`SharpHound.exe`) > Open `/var/www/html` as root > Create folder `drop` > Paste `SharpHound.exe` inside > `sudo systemctl start apache2`

## 4. Collect AD Data (Windows 10 — Domain Admin)
Browser > `http://192.168.10.3/drop/` > Download `SharpHound.exe` > CMD > `cd Downloads` > `dir` > `SharpHound.exe --CollectionMethods All --Domain surya.com --ZipFileName BadBlood_data.zip` *(use `.\SharpHound.exe` in PowerShell)*

## 5. Ingest & Analyze Attack Paths (Kali Linux)
Transfer `BadBlood_data.zip` to Kali > Browser (`localhost:8080`) > **Quick Upload** (drop `.zip`) > **SPECTEROPS** > **Query Library** > **Quick Start** > **What is Cypher** > Review attack paths
