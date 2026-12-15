# OverTheWire Bandit Level 25 → Level 26 Walkthrough

**Goal:** Logging in to `bandit26` is easy with the key from the home directory, but its shell is not `/bin/bash`.

[Official level page](https://overthewire.org/wargames/bandit/bandit26.html)

## Commands

```bash
# make your terminal only 5 or 6 lines high first
ssh -i bandit26.sshkey -p 2220 bandit26@localhost
# at --More-- press v to open vi, then:
:set shell=/bin/bash
:shell
cat /etc/bandit_pass/bandit26
```

## Notes

**The problem**

The shell for `bandit26` is not `/bin/bash` but a custom script that shows some ASCII art and disconnects you right away.

**The solution, step by step**

1. **Shrink your terminal.** This is the key step. The script shows the text with `more`, and `more` only pauses if the text is **taller** than your window. Before connecting, make the terminal very small (about 5 or 6 lines high).
2. **Connect** with the SSH key from the home directory of `bandit25`: `ssh -i bandit26.sshkey -p 2220 bandit26@localhost`. (If you are on your Kali machine, connect to `bandit25` first.)
3. **Trap `more`.** Because the window is tiny, you will see `--More--` at the bottom and the script waits. **Don't press Space.**
4. **Launch `vi`.** `more` has a hidden feature: pressing **`v`** opens the current file in `vi`.
5. **Escape.** Inside `vi` you can run system commands. Type `:set shell=/bin/bash` and press Enter (this sets `vi`'s shell to Bash), then type `:shell` and press Enter (this starts that shell).

<img width="420" alt="Level 25 screenshot" src="../images/43_20260202142519.png" />

## Cheat sheets

- [more, vi and id](../CheatSheets/more-vi-id.md)

---

[← Level 24](bandit-level-24.md) | [All levels](../README.md#levels) | [Level 26 →](bandit-level-26.md)
