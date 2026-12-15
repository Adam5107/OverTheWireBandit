# OverTheWire Bandit Level 15 → Level 16 Walkthrough

**Goal:** Submit the password of the current level to port 30001 on localhost, using SSL/TLS.

[Official level page](https://overthewire.org/wargames/bandit/bandit16.html)

## Commands

```bash
openssl s_client -connect localhost:30001 -quiet
# then paste the current password
```

## Notes

_No screenshot for this level._

This time the port uses SSL/TLS, so `nc` can't do the "handshake". We use `openssl s_client` to connect, then enter the password.

## Cheat sheets

- [Networking](../CheatSheets/networking.md)

---

[← Level 14](bandit-level-14.md) | [All levels](../README.md#levels) | [Level 16 →](bandit-level-16.md)
