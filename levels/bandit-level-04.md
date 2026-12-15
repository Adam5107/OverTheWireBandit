# OverTheWire Bandit Level 4 → Level 5 Walkthrough

**Goal:** The password is in the only human-readable file in the `inhere` directory.

[Official level page](https://overthewire.org/wargames/bandit/bandit5.html)

## Commands

```bash
cd inhere
ls -al
file ./-*
cat ./<the file that "file" reports as ASCII text>
```

## Notes

<img width="476" alt="Level 4 screenshot" src="../images/03_20260124160608.png" />

<img width="542" alt="Level 4 screenshot" src="../images/04_20260124160704.png" />

`file` shows the type of each file, so the only one reported as ASCII text is the one to read.

## Cheat sheets

- [find](../CheatSheets/find.md)

---

[← Level 3](bandit-level-03.md) | [All levels](../README.md#levels) | [Level 5 →](bandit-level-05.md)
