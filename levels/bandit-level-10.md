# OverTheWire Bandit Level 10 → Level 11 Walkthrough

**Goal:** `data.txt` contains base64-encoded data.

[Official level page](https://overthewire.org/wargames/bandit/bandit11.html)

## Commands

```bash
base64 -d data.txt
```

## Notes

<img width="641" alt="Level 10 screenshot" src="../images/13_20260125100525.png" />

The password was encoded, so we decode it with the `-d` option of the `base64` command.

## Cheat sheets

- [Text processing](../CheatSheets/text-processing.md)

---

[← Level 9](bandit-level-09.md) | [All levels](../README.md#levels) | [Level 11 →](bandit-level-11.md)
