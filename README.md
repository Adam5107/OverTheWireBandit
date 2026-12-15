# OverTheWire Bandit Walkthrough: Solutions for Levels 0–34

A complete **OverTheWire Bandit walkthrough** with a step-by-step solution for every level from **Level 0 to Level 34**: the goal, the commands that solve it, an explanation of why they work, and screenshots. It also includes Linux cheat sheets for the tools Bandit teaches, like `find`, `grep`, SSH, `nc`, `openssl`, `nmap`, cron and Git.

Good for beginners learning the Linux command line and for CTF players who are stuck on a level and want a hint, without spoiling the passwords.

## 📖 About This Repository

This repository documents my journey through the **OverTheWire Bandit** wargame, taking the challenge from **Level 0 to Level 34**.

More than just a list of passwords, this project serves as a **Linux study guide**. It breaks down the methodology behind every solution, explaining *why* commands work and detailing the underlying system administration concepts (Cron, SUID, Permissions, Standard Streams).

Whether you are a beginner looking to learn the shell or a CTF player needing a quick reference, these notes are structured to help you master the command line.

> **No passwords here.** OverTheWire asks players not to publish level passwords, so every password in the screenshots is blurred and the commands use placeholders like `<bandit24 password>`.

## Levels

Each Bandit level has its own page with the goal, the commands, my notes and screenshots.

| Level | Topic | Cheat sheets |
| --- | --- | --- |
| [0 → 1](levels/bandit-level-00.md) | SSH login | [find](CheatSheets/find.md) |
| [1 → 2](levels/bandit-level-01.md) | File named `-` | [find](CheatSheets/find.md) |
| [2 → 3](levels/bandit-level-02.md) | Spaces and dashes in a file name | [find](CheatSheets/find.md) |
| [3 → 4](levels/bandit-level-03.md) | Hidden files | [find](CheatSheets/find.md) |
| [4 → 5](levels/bandit-level-04.md) | Finding the human-readable file | [find](CheatSheets/find.md) |
| [5 → 6](levels/bandit-level-05.md) | find by size and permissions | [find](CheatSheets/find.md) |
| [6 → 7](levels/bandit-level-06.md) | find by owner and group | [find](CheatSheets/find.md) |
| [7 → 8](levels/bandit-level-07.md) | grep | [Text processing](CheatSheets/text-processing.md), [Pipes](CheatSheets/pipes.md) |
| [8 → 9](levels/bandit-level-08.md) | sort and uniq | [Text processing](CheatSheets/text-processing.md), [Pipes](CheatSheets/pipes.md) |
| [9 → 10](levels/bandit-level-09.md) | strings | [Text processing](CheatSheets/text-processing.md), [Pipes](CheatSheets/pipes.md) |
| [10 → 11](levels/bandit-level-10.md) | base64 | [Text processing](CheatSheets/text-processing.md) |
| [11 → 12](levels/bandit-level-11.md) | ROT13 with tr | [Text processing](CheatSheets/text-processing.md), [Pipes](CheatSheets/pipes.md) |
| [12 → 13](levels/bandit-level-12.md) | Hexdump and repeated compression | [Text processing](CheatSheets/text-processing.md) |
| [13 → 14](levels/bandit-level-13.md) | SSH private key | [Networking](CheatSheets/networking.md) |
| [14 → 15](levels/bandit-level-14.md) | Sending data to a port | [Networking](CheatSheets/networking.md) |
| [15 → 16](levels/bandit-level-15.md) | SSL/TLS with openssl | [Networking](CheatSheets/networking.md) |
| [16 → 17](levels/bandit-level-16.md) | Port scan and SSL | [Networking](CheatSheets/networking.md) |
| [17 → 18](levels/bandit-level-17.md) | diff | [diff](CheatSheets/diff.md) |
| [18 → 19](levels/bandit-level-18.md) | Login block in .bashrc | [Networking](CheatSheets/networking.md) |
| [19 → 20](levels/bandit-level-19.md) | Setuid binary | [Setuid](CheatSheets/setuid.md) |
| [20 → 21](levels/bandit-level-20.md) | Listener and setuid client | [Setuid](CheatSheets/setuid.md), [Job control](CheatSheets/job-control.md), [Networking](CheatSheets/networking.md) |
| [21 → 22](levels/bandit-level-21.md) | Reading a cron job | [Cron](CheatSheets/cron.md) |
| [22 → 23](levels/bandit-level-22.md) | Cron script with md5sum | [Cron](CheatSheets/cron.md), [Bash scripting](CheatSheets/bash-scripting.md) |
| [23 → 24](levels/bandit-level-23.md) | Your own script run by cron | [Cron](CheatSheets/cron.md), [Bash scripting](CheatSheets/bash-scripting.md) |
| [24 → 25](levels/bandit-level-24.md) | Brute-forcing a PIN | [Bash scripting](CheatSheets/bash-scripting.md), [Networking](CheatSheets/networking.md) |
| [25 → 26](levels/bandit-level-25.md) | Escaping a restricted shell with more and vi | [more / vi / id](CheatSheets/more-vi-id.md) |
| [26 → 27](levels/bandit-level-26.md) | Setuid binary again | [Setuid](CheatSheets/setuid.md) |
| [27 → 28](levels/bandit-level-27.md) | git clone | [Git](CheatSheets/git.md) |
| [28 → 29](levels/bandit-level-28.md) | git log | [Git](CheatSheets/git.md) |
| [29 → 30](levels/bandit-level-29.md) | git branches | [Git](CheatSheets/git.md) |
| [30 → 31](levels/bandit-level-30.md) | git tags | [Git](CheatSheets/git.md) |
| [31 → 32](levels/bandit-level-31.md) | git push | [Git](CheatSheets/git.md) |
| [32 → 33](levels/bandit-level-32.md) | The uppercase shell | [Bash scripting](CheatSheets/bash-scripting.md) |
| [33 → 34](levels/bandit-level-33.md) | The end |  |

## Cheat Sheets

- [find.md](CheatSheets/find.md): Searching for files by name, size, owner and permissions (levels 0 → 7)
- [text-processing.md](CheatSheets/text-processing.md): grep, strings, sort/uniq, base64, tr, archives and xxd (levels 7 → 13)
- [pipes.md](CheatSheets/pipes.md): How the pipe `|` chains commands together (levels 7 onward)
- [networking.md](CheatSheets/networking.md): ssh, scp, nc, telnet, openssl, nmap, ss, netstat, socat (levels 13 → 17)
- [diff.md](CheatSheets/diff.md): Comparing two files line by line (levels 17 → 18)
- [setuid.md](CheatSheets/setuid.md): SUID binaries and how to use them (levels 18 → 21)
- [job-control.md](CheatSheets/job-control.md): Background jobs, tmux and screen (levels 20 → 21)
- [cron.md](CheatSheets/cron.md): Cron jobs and crontab format (levels 21 → 24)
- [bash-scripting.md](CheatSheets/bash-scripting.md): Bash scripting notes from NetworkChuck's videos (levels 22 → 25)
- [more-vi-id.md](CheatSheets/more-vi-id.md): Reading with more, editing with vi, checking id (levels 25 → 26)
- [git.md](CheatSheets/git.md): Git basics and the history, branch and tag tricks (levels 27 → 32)

## Repository layout

- `levels/`: one page per level.
- `CheatSheets/`: reference notes for the tools used in the levels.
- `images/`: the screenshots used in the level pages.
