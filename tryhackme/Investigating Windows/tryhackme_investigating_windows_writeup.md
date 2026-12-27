# TryHackMe: Investigating Windows — Writeup

A walkthrough and investigation summary for the **Investigating Windows** room on TryHackMe. This writeup documents the exact commands, tools, and artifacts used to uncover the compromise on a Windows machine.

---

## Investigation Findings

### 1. What's the version and year of the Windows machine?
* **Answer:** `Windows Server 2016`
* **Method:** Ran the `systeminfo` command in PowerShell to inspect the OS name and version details.

```powershell
systeminfo
```

---

### 2. Which user logged in last?
* **Answer:** `Administrator`
* **Method:** Opened **Event Viewer** (`Windows Logs` → `Security`) and filtered for **Event ID `4624`** (Successful Logon). Checking the most recent log entry revealed `Administrator`.

---

### 3. When did John log onto the system last?
* **Answer:** `03/02/2019 5:48:32 PM`
* **Method:** Listed local user accounts using `net users`, then inspected John's account details with `net user John` to find the **Last logon** timestamp.

```powershell
net users
net user John
```

---

### 4. What IP does the system connect to when it first starts?
* **Answer:** `10.34.2.3`
* **Method:** Checked the Windows startup registry key for persistence mechanisms using PowerShell:

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
```

* **Finding:** The `UpdateSvc` entry was configured to run:
  ```text
  C:\TMP\p.exe -s \\10.34.2.3 'net user' > C:\TMP\o2.txt
  ```

---

### 5. What two accounts had administrative privileges (other than the Administrator user)?
* **Answer:** `Guest, Jenny`
* **Method:** Checked the members of the local Administrators group using `net localgroup Administrators` (you can also enumerate users in PowerShell with `Get-LocalUser`).

```powershell
net localgroup Administrators
```

---

### 6. What's the name of the scheduled task that is malicious?
* **Answer:** `Clean file system`
* **Method:** You can list tasks via PowerShell (`Get-ScheduledTask`) or inspect them through the **Task Scheduler** GUI. Using Task Scheduler, I found a suspicious task named **Clean file system** configured to run daily. Checking its **Actions** tab revealed the script path and port used for the next two questions.

```powershell
Get-ScheduledTask
```

---

### 7. What file was the task trying to run daily?
* **Answer:** `nc.ps1`
* **Method:** Found in the **Actions** tab of the `Clean file system` scheduled task (`C:\TMP\nc.ps1 -l 1348`).

---

### 8. What port did this file listen locally for?
* **Answer:** `1348`
* **Method:** Found in the **Actions** tab of the `Clean file system` scheduled task (`-l 1348`).

---

### 9. When did Jenny last logon?
* **Answer:** `Never`
* **Method:** Checked Jenny's account information using the `net user` command:

```powershell
net user Jenny
```

---

### 10. During the compromise, at what time did Windows first assign special privileges to a new logon?
* **Answer:** `03/02/2019 4:04:49 PM`
* **Method:** Opened **Event Viewer** (`Windows Logs` → `Security`) and filtered for **Event ID `4732`** to locate the timestamp during the compromise.

---

### 11. What tool was used to get Windows passwords?
* **Answer:** `Mimikatz`
* **Method:** Found an output file named `mim-out` located inside the `C:\TMP` directory.

---

### 12. What was the attacker's external command and control server's IP?
* **Answer:** `76.32.97.132`
* **Method:** Inspected the Windows hosts file at `C:\Windows\System32\drivers\etc\hosts` and spotted DNS poisoning entries redirecting `google.com` to `76.32.97.132`.

```text
76.32.97.132 google.com
76.32.97.132 www.google.com
```

---

### 13. What was the extension name of the shell uploaded via the server's website?
* **Answer:** `.jsp`
* **Method:** Navigated to the web root directory at `C:\inetpub\wwwroot` and found uploaded `.jsp` files (`b.jsp`, `tests.jsp`).

---

### 14. What was the last port the attacker opened?
* **Answer:** `1337`
* **Method:** Opened **Windows Firewall with Advanced Security** → **Inbound Rules** and found a custom rule (`Allow outside connections for development...`) allowing TCP traffic on Local Port `1337`.

---

### 15. Check for DNS poisoning, what site was targeted?
* **Answer:** `google.com`
* **Method:** Confirmed from the modified `C:\Windows\System32\drivers\etc\hosts` file discovered in Question 12.

---

## Summary of Key Indicators of Compromise (IoCs)

| Category | Indicator / Artifact |
| :--- | :--- |
| **Compromised / Rogue Accounts** | `Guest`, `Jenny` (added to Administrators) |
| **Registry Persistence** | `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` → `UpdateSvc` (`10.34.2.3`) |
| **Scheduled Task** | `Clean file system` → `C:\TMP\nc.ps1 -l 1348` |
| **Credential Dumping** | `Mimikatz` (`C:\TMP\mim-out`) |
| **Web Shell** | `.jsp` files in `C:\inetpub\wwwroot` |
| **Firewall Rule** | Inbound TCP Port `1337` |
| **DNS Poisoning / C2 IP** | `76.32.97.132` (`google.com`) |
