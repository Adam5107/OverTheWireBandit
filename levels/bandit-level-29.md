# OverTheWire Bandit Level 29 → Level 30 Walkthrough

**Goal:** Clone the `bandit29-git` repository. The password is not on the main branch.

[Official level page](https://overthewire.org/wargames/bandit/bandit30.html)

## Commands

```bash
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
cd repo
git branch -a
git switch --detach remotes/origin/dev
git log -p
```

## Notes

<img width="680" alt="Level 29 screenshot" src="../images/50_20260203094632.png" />

<img width="533" alt="Level 29 screenshot" src="../images/51_20260203094731.png" />

## Cheat sheets

- [Git](../CheatSheets/git.md)

---

[← Level 28](bandit-level-28.md) | [All levels](../README.md#levels) | [Level 30 →](bandit-level-30.md)
