# TryHackMe Advent of Cyber 2026 Day 17 Answers: Unwrap the Evidence (THM AoC 2026)
- **Date:** December 17, 2026
- **Focus:** Digital Forensics, File Signatures (Magic Bytes), EXIF & Steganography

## 🎯 Key Concepts & Findings
- **Magic Bytes Repair:** The corrupted evidence initially identified as `data`; restoring the **JPEG** signature (`FF D8 FF`) recovered the image.
- **Metadata & Hidden Payload:** EXIF timestamps revealed `2026:12:15 03:47:22` with GPS coordinates pointing to **London**. Running `binwalk` uncovered an embedded **ZIP** archive protected by `bl4ck0ut`, containing C2 IP `10.10.13.37` and instructions to disable **grid lockout**.

## 📝 Room Walkthrough Q&A
| Question | Answer |
| :--- | :--- |
| When you first run the file command on the evidence (before repairing it), what does the system report the file type as? | `data` |
| What type of file is the evidence? | `JPEG` |
| What is the full magic byte signature (in hex) you restored to revive the evidence file? | `FF D8 FF` |
| What did the bandits name this operation? | `OPERATION-BLACKOUT` |
| What is the original date and time the grid_dump photo was taken? | `2026:12:15 03:47:22` |
| Paste the GPS coordinates into a mapping service. Which city do they point to? | `London` |
| What password did you find hidden inside the file? | `bl4ck0ut` |
| According to the binwalk output, what type of file is hidden inside the image? | `ZIP` |
| According to the recovered note, what is the IP address of the GET Bandits’ control server? | `10.10.13.37` |
| According to the note, what must be disabled to restore the power? | `grid lockout` |
