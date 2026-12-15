# OverTheWire Bandit Level 8 → Level 9 Walkthrough

**Goal:** The password is the only line in `data.txt` that appears just once.

[Official level page](https://overthewire.org/wargames/bandit/bandit9.html)

## Commands

```bash
sort data.txt | uniq -u
```

## Notes

<img width="371" alt="Level 8 screenshot" src="../images/11_20260125095508.png" />

`uniq` only compares neighbouring lines, so the file has to be sorted first.

## Cheat sheets

- [Text processing](../CheatSheets/text-processing.md)
- [Pipes](../CheatSheets/pipes.md)

---

[← Level 7](bandit-level-07.md) | [All levels](../README.md#levels) | [Level 9 →](bandit-level-09.md)
