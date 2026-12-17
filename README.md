# kabeer-soc-triage-tool
Simple all-in-one Windows Batch &amp; PowerShell tool (soc.bat) for L1 SOC host triage: active connections, PID hashes/signatures, open ports, and non-Microsoft scheduled tasks.
# Kabeer SOC Triage Tool

A simple, all-in-one Windows Batch & PowerShell script (`soc.bat`) for **Tier-1 SOC Host & Network Triage**.

## Why I Built This Tool
When I started learning Blue Team and SOC Tier-1 work, I always had to type many different commands in Command Prompt and PowerShell to check one computer. For example, I used `netstat` for connections, other commands for file paths, hashes, open ports, and scheduled tasks. Doing this one by one took too much time.

So, I came up with my own idea: **build one simple all-in-one `.bat` tool** where I can monitor everything from one clean menu. I designed the idea and workflow myself, and I also took some AI assistance to fix syntax issues and make the PowerShell parts work smoothly inside a batch file. My goal was to make a fast, practical tool for Tier-1 SOC triage and endpoint investigation without making the script messy or hard to read.

---

## Lab Setup & Privacy Redaction
- **Environment:** Windows 10 Virtual Machine (VMware Workstation)
- **Script File:** `soc.bat` (Run as Administrator)
- **Data Privacy:** Before publishing these results, I manually redacted sensitive information like my PC name, username, user profile path, private IP addresses, public IP addresses, link-local IPv6 addresses, and unique task IDs.

---

## Features & Menu
When you run `soc.bat`, it opens a simple 5-option menu:
1. **System Info and Active Connections** – Shows system details and all `ESTABLISHED` TCP connections with process names and unique PIDs.
2. **PID Investigation (Single / Multiple / All)** – Checks one PID, multiple PIDs, or all active PIDs at once. Shows the file path, parent process, command line, SHA-256 hash, and digital signature.
3. **Open Ports (TCP + UDP)** – Lists all listening TCP ports and active UDP endpoints with their local address, port, PID, and process name.
4. **Persistence Check (Non-Microsoft Scheduled Tasks)** – Filters scheduled tasks to show non-Microsoft tasks that could be used for persistence.
5. **Exit Tool Only** – Cleans temporary files and exits the script while keeping the Command Prompt window open so you can run extra commands manually.

---

## Step-by-Step Testing & Investigation

### 1. System Info & Active Connections (Option 1)
First, I selected Option 1 to get a quick snapshot of the system and active internet connections. The tool showed the date, time, and all `ESTABLISHED` connections.

**Findings:**
- Active connections on port `443` and port `80` for `SkypeApp` (PID `4324`) and `svchost` (PIDs `340` and `5900`).
- At the bottom, the tool automatically listed all unique active PIDs (`340, 4324, 5900`) so I could check them in the next step.

---

### 2. Investigating All Active PIDs (Option 2)
Next, I chose Option 2 and typed `all` to investigate every PID from Step 1 at the same time.

**Findings:**
- **PID 340 (`svchost.exe`):** Running from `C:\Windows\System32\`, parent is `services.exe`, and it has a `Valid` Microsoft signature. This is a normal Windows service.
- **PID 4324 (`SkypeApp.exe`):** Running from `C:\Program Files\WindowsApps\...` with parent `svchost.exe`. Even though the signature showed `NotSigned` (because Windows Store UWP apps use catalog signatures), the protected `WindowsApps` folder and publisher ID confirmed it is a genuine Microsoft Store app.
- **PID 5900 (`svchost.exe`):** Parent is `services.exe (PID 636)`. Path and hash showed `N/A` because it is a protected Windows service process.

---

### 3. Checking Open TCP & UDP Ports (Option 3)
Then, I selected Option 3 to see which ports were open and listening on the machine.

**Findings:**
- Standard Windows services like `svchost`, `lsass`, `services`, `spoolsv`, and `System` were listening on normal system ports (`135`, `139`, `445`, `5040`, and `49664–49669`).
- `OneDrive.Sync.Service` (PID `7688`) was listening only on `::1` (IPv6 loopback) port `42050`, which means it is only accessible locally inside the computer.
- UDP endpoints like `5353`, `5355`, and `1900` were used by `svchost` for normal local network discovery.

---

### 4. Persistence Check – Non-Microsoft Scheduled Tasks (Option 4)
After checking ports, I ran Option 4 to look for non-Microsoft scheduled tasks that attackers sometimes use to stay on a system.

**Findings:**
- The scan found three OneDrive tasks (`OneDrive Reporting Task`, `OneDrive Standalone Update Task`, and `OneDrive Startup Task`).
- These are normal background update and reporting tasks for Microsoft OneDrive, with no suspicious scripts or unknown programs.

---

### 5. Exiting Tool & Manual Process Termination Test (Option 5 + `taskkill`)
Finally, I used Option 5 to exit the tool without closing the Command Prompt window. Because the terminal stayed open, I tested terminating the background `SkypeApp` process manually using its PID:

```cmd
taskkill /pid 4324
```

Windows returned `SUCCESS: Sent termination signal to the process with PID 4324.` When I checked again later, Windows automatically restarted `SkypeApp` in the background, which helped me learn how UWP background apps behave in Windows 10.

---

## How to Run
1. Download `soc.bat` from this repository.
2. Right-click `soc.bat` and select **Run as administrator**.
3. Choose an option (`1` to `5`) from the menu.

---

## What I Learned
- How to combine Windows Batch and PowerShell into one fast SOC triage tool.
- How to check active connections, open ports, file hashes, parent processes, and scheduled tasks during Tier-1 investigation.
- Why UWP Store apps (like `SkypeApp`) show `NotSigned` in standard Authenticode checks and auto-restart in the background.
- How to properly redact private data before sharing security reports online.

---

## Disclaimer
This tool is created for **educational purposes and defensive lab practice** only. Run it only on systems you own or have permission to analyze.

[Visit My GitHub Portfolio][https://github.com/kabeershehzad/kabeer-soc-triage-tool/blob/main/Project%20Title_%20Kabeer%20SOC%20Triage%20Tool%20(Windows%20Host%20%26%20Network%20Triage%20Script).pdf]
