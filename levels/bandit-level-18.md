# OverTheWire Bandit Level 18 → Level 19 Walkthrough

**Goal:** The password is in `readme` in the home directory, but `.bashrc` logs you out as soon as you log in.

[Official level page](https://overthewire.org/wargames/bandit/bandit19.html)

## Commands

```bash
ssh -p 2220 bandit18@bandit.labs.overthewire.org -t "/bin/sh"
cat readme
```

## Notes

**Common CTF trick: the "login block"**

If you log in to a Bandit level and the connection closes right away, a script in `.bashrc` or `.profile` may be ending your session. You can often get around this by telling SSH to run a different shell:

```bash
ssh banditX@localhost -t "/bin/sh"
```

<img width="590" alt="Level 18 screenshot" src="../images/30_20260129175118.png" />

And then we `cat` the file.

## Cheat sheets

- [Networking](../CheatSheets/networking.md)

---

[← Level 17](bandit-level-17.md) | [All levels](../README.md#levels) | [Level 19 →](bandit-level-19.md)
