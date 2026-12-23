# WADF202 Steganography & Evidence Handling Lab

**Student:** Usama Samaila Moriki  
**Course:** WADF202 (Basic Cybersecurity & Digital Forensics)  
**Environment:** Windows Host + Kali Linux VM (VirtualBox)  
**Status:** Partial submission — local baseline & blockers documented  

## Repository Contents

- `WADF202_Lab_Report_Usama_Samaila_Moriki.pdf` — Main lab report (Sections 1–7, screenshot checklist, and troubleshooting log)
- `evidence_notes/lab_summary.txt` — Plain-text workspace notes and status log
- `evidence_notes/hashes.txt` — SHA-256 integrity hashes (when generated)
- `screenshots/` — Numbered evidence captures (`Fig1`–`Fig6`)

## Summary of Work Completed

- Created an isolated offline lab workspace at `~/wadf202_lab` and `~/wadf202_lab/evidence_notes`.
- Verified system/storage baseline (`uname -r`, `df -h /`) and checked local tool availability (`steghide`, `binwalk`, `exiftool`, `foremost`, `fls`).
- Structured the report with Sections 1–7, a screenshot tracking checklist, and honest chain-of-custody notes.

## Challenges & Limitations (Deferred Steps)

File-dependent carrier image extraction steps are flagged for follow-up rather than fabricated due to three environment blockers:

1. **VirtualBox `vboxsf` mismatch:** Automount reported an unsupported `tag` parameter (`mount.vboxsf` failed).
2. **DNS / `apt` failure:** Kali could not resolve `http.kali.org` to refresh or reinstall Guest Additions packages.
3. **Network / subnet mismatch:** Bridged adapter state and host IP addresses prevented direct local file retrieval.

## Verification Before Grading

- Confirm the PDF opens cleanly with all figures captioned.
- Match any recorded file hashes against the exact filenames in `evidence_notes/`.
