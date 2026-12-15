# OverTheWire Bandit Level 1 → Level 2 Walkthrough

**Goal:** The password is in a file called `-` in the home directory.

[Official level page](https://overthewire.org/wargames/bandit/bandit2.html)

## Commands

```bash
cat ./-
```

## Notes

<img width="349" alt="Level 1 screenshot" src="../images/01_20260124153451.png" />

A file name that starts with a dash (`-`) is read by most commands as an option, and `cat -` reads from standard input instead of the file. Giving the path `./-` makes it a normal file name.

## Cheat sheets

- [find](../CheatSheets/find.md)

---

[← Level 0](bandit-level-00.md) | [All levels](../README.md#levels) | [Level 2 →](bandit-level-02.md)
