# TryHackMe Advent of Cyber 2026 Day 18 Answers: Homemade (THM AoC 2026)
- **Date:** December 18, 2026
- **Focus:** Windows LOLBins (LOLBAS), Sysmon Logs & Persistence

## 🎯 Key Concepts & Findings
- **Living Off the Land:** Investigated abused native Windows binaries cataloged in the **LOLBAS** project. Sysmon showed `explorer.exe` spawning `powershell.exe`, decoding a Base64 command to download `http://179.197.236.7/update.ps1` and execute it in memory via `IEX`.
- **Staging & Persistence:** `certutil` was abused with `-urlcache -split -f` to write `C:\Windows\stage2.exe`, followed by `schtasks.exe` creating a scheduled task running as `SYSTEM`.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| What is the name of the project that catalogs known Windows LOLBins and their documented abuse techniques? | `LOLBAS` |
| Which process is the parent of powershell.exe in the Sysmon log? | `explorer.exe` |
| After decoding the Base64 command, what URL does the script attempt to download from? | `http://179.197.236.7/update.ps1` |
| Which PowerShell command did the attacker use to run the downloaded script directly in memory? | `IEX` |
| What certutil flag combination is being abused here to download a file instead of caching a certificate? | `-urlcache -split -f` |
| Where is the file written to disk as a result of the command? | `C:\Windows\stage2.exe` |
| What native Windows utility is used to establish persistence in this stage? | `schtasks.exe` |
| What user context does the scheduled task run as? | `SYSTEM` |
