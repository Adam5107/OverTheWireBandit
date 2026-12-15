# OverTheWire Bandit Level 27 → Level 28 Walkthrough

**Goal:** There is a git repository for user `bandit27-git`. Clone it and find the password.

[Official level page](https://overthewire.org/wargames/bandit/bandit28.html)

## Commands

```bash
cd $(mktemp -d)
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cat repo/README
```

## Notes

<img width="755" alt="Level 27 screenshot" src="../images/45_20260202182244.png" />

<img width="545" alt="Level 27 screenshot" src="../images/46_20260202182313.png" />

## Cheat sheets

- [Git](../CheatSheets/git.md)

---

[← Level 26](bandit-level-26.md) | [All levels](../README.md#levels) | [Level 28 →](bandit-level-28.md)
