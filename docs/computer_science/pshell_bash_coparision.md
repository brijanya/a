# PowerShell vs Bash Commands

Here is a quick cheat sheet comparing common Bash and PowerShell commands for everyday file, system, and text tasks.

## File & Directory Management

| Action | Bash | PowerShell (Native) | PowerShell Alias |
| --- | --- | --- | --- |
| List files | `ls` | `Get-ChildItem` | `ls`, `dir`, `gci` |
| Current directory | `pwd` | `Get-Location` | `pwd`, `gl` |
| Change directory | `cd folder` | `Set-Location folder` | `cd`, `sl` |
| Create folder | `mkdir folder` | `New-Item -ItemType Directory folder` | `mkdir`, `md` |
| Create empty file | `touch file.txt` | `New-Item file.txt` | `ni` |
| Copy file | `cp a.txt b.txt` | `Copy-Item a.txt b.txt` | `cp`, `copy`, `cpi` |
| Move / Rename | `mv a.txt b.txt` | `Move-Item a.txt b.txt` | `mv`, `move`, `mi` |
| Delete file | `rm file.txt` | `Remove-Item file.txt` | `rm`, `del`, `ri` |
| Delete folder | `rm -rf folder` | `Remove-Item -Recurse -Force folder` | `rm -r -fo folder` |

## Viewing & Searching Text

| Action | Bash | PowerShell (Native) | PowerShell Alias |
| --- | --- | --- | --- |
| Read entire file | `cat file.txt` | `Get-Content file.txt` | `cat`, `type`, `gc` |
| First 10 lines | `head file.txt` | `Get-Content file.txt -Head 10` | `cat file.txt -Head 10` |
| Last 10 lines | `tail file.txt` | `Get-Content file.txt -Tail 10` | `cat file.txt -Tail 10` |
| Search text in files | `grep "word" file.txt` | `Select-String "word" file.txt` | `sls` |

## System & Utilities

| Action | Bash | PowerShell (Native) | PowerShell Alias |
| --- | --- | --- | --- |
| Clear screen | `clear` | `Clear-Host` | `clear`, `cls` |
| Running processes | `ps` | `Get-Process` | `ps`, `gps` |
| Stop a process | `kill 1234` | `Stop-Process -Id 1234` | `kill`, `spps` |
| Command history | `history` | `Get-History` | `h`, `ghy` |
| Manual / Help | `man ls` | `Get-Help Get-ChildItem` | `man`, `help` |

> **Note:** Even when using Bash aliases in PowerShell (like `ls` or `rm`), flags still follow PowerShell's style (`-Force`, `-Recurse`) rather than Bash's flags (`-la`, `-rf`).
