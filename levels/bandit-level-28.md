# OverTheWire Bandit Level 28 → Level 29 Walkthrough

**Goal:** Clone the `bandit28-git` repository. The password was removed from the current file but is still in its history.

[Official level page](https://overthewire.org/wargames/bandit/bandit29.html)

## Commands

```bash
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
cd repo
git log -p
```

## Notes

<img width="733" alt="Level 28 screenshot" src="../images/47_20260202182819.png" />

<img width="391" alt="Level 28 screenshot" src="../images/48_20260202182840.png" />

The password is hidden, so we look at the older versions of this note to see if it was written there by mistake:

<img width="762" alt="Level 28 screenshot" src="../images/49_20260202183017.png" />

## Cheat sheets

- [Git](../CheatSheets/git.md)

---

[← Level 27](bandit-level-27.md) | [All levels](../README.md#levels) | [Level 29 →](bandit-level-29.md)
