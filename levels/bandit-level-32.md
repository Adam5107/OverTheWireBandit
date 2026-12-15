# OverTheWire Bandit Level 32 → Level 33 Walkthrough

**Goal:** After logging in you are in a shell that turns everything you type into UPPERCASE.

[Official level page](https://overthewire.org/wargames/bandit/bandit33.html)

## Commands

```bash
$0
cat /etc/bandit_pass/bandit33
```

## Notes

**The problem: the uppercase shell**

Whatever you type is turned into **UPPERCASE** before it runs. If you type `ls`, the shell runs `LS`, and because Linux commands are case-sensitive every command fails with an error like `sh: 1: LS: not found`.

**The solution**

Trick the shell into starting a new, normal shell by typing `$0` and pressing Enter. You will get a normal prompt (usually just `$`). Try `ls` or `id`: if they work, you have escaped.

**How it works**

- `$0` is a special variable that holds the **name of the current program**, here the shell itself (`sh`).
- The shell expands the variable *first* and gets `sh`, which is lowercase.
- It then runs `sh`, which starts a **new** shell inside the restricted one, without the uppercase script.

<img width="360" alt="Level 32 screenshot" src="../images/57_20260203113005.png" />

<img width="707" alt="Level 32 screenshot" src="../images/58_20260203113040.png" />

There is also a simpler method:

<img width="301" alt="Level 32 screenshot" src="../images/59_20260203113146.png" />

## Cheat sheets

- [Bash scripting](../CheatSheets/bash-scripting.md)

---

[← Level 31](bandit-level-31.md) | [All levels](../README.md#levels) | [Level 33 →](bandit-level-33.md)
