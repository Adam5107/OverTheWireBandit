# OverTheWire Bandit Level 14 → Level 15 Walkthrough

**Goal:** Submit the password of the current level to port 30000 on localhost.

[Official level page](https://overthewire.org/wargames/bandit/bandit15.html)

## Commands

```bash
nc localhost 30000
# then paste the current password
```

## Notes

_No screenshot for this level._

The port is not encrypted, so we can use `telnet` or `nc` to connect, then enter the password of the current level.

## Cheat sheets

- [Networking](../CheatSheets/networking.md)

---

[← Level 13](bandit-level-13.md) | [All levels](../README.md#levels) | [Level 15 →](bandit-level-15.md)
