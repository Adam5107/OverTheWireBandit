# OverTheWire Bandit Level 5 → Level 6 Walkthrough

**Goal:** Somewhere under `inhere` is a file that is human-readable, exactly 1033 bytes and not executable.

[Official level page](https://overthewire.org/wargames/bandit/bandit6.html)

## Commands

```bash
cd inhere
find . -type f -size 1033c ! -executable
cat ./maybehere07/.file2
```

## Notes

<img width="952" alt="Level 5 screenshot" src="../images/05_20260124161751.png" />

<img width="1077" alt="Level 5 screenshot" src="../images/06_20260124161853.png" />

<img width="578" alt="Level 5 screenshot" src="../images/07_20260124161927.png" />

## Cheat sheets

- [find](../CheatSheets/find.md)

---

[← Level 4](bandit-level-04.md) | [All levels](../README.md#levels) | [Level 6 →](bandit-level-06.md)
