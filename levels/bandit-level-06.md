# OverTheWire Bandit Level 6 → Level 7 Walkthrough

**Goal:** The password is stored somewhere on the server in a file owned by user `bandit7` and group `bandit6`, 33 bytes in size.

[Official level page](https://overthewire.org/wargames/bandit/bandit7.html)

## Commands

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

## Notes

<img width="946" alt="Level 6 screenshot" src="../images/08_20260124205000.png" />

<img width="368" alt="Level 6 screenshot" src="../images/09_20260124205039.png" />

`2>/dev/null` hides all the "Permission denied" errors so only the real result is left.

## Cheat sheets

- [find](../CheatSheets/find.md)

---

[← Level 5](bandit-level-05.md) | [All levels](../README.md#levels) | [Level 7 →](bandit-level-07.md)
