# OverTheWire Bandit Level 2 → Level 3 Walkthrough

**Goal:** The password is in a file called `--spaces in this filename--` in the home directory.

[Official level page](https://overthewire.org/wargames/bandit/bandit3.html)

## Commands

```bash
cat -- "--spaces in this filename--"
# or
cat ./"--spaces in this filename--"
```

## Notes

_No screenshot for this level._

The quotes keep the spaces in one name, and `--` (or `./`) stops `cat` from reading the leading dashes as options.

## Cheat sheets

- [find](../CheatSheets/find.md)

---

[← Level 1](bandit-level-01.md) | [All levels](../README.md#levels) | [Level 3 →](bandit-level-03.md)
