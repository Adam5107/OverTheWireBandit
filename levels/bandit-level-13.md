# OverTheWire Bandit Level 13 → Level 14 Walkthrough

**Goal:** There is no password for the next level, only a private SSH key that logs in as `bandit14`. The password is then in `/etc/bandit_pass/bandit14`.

[Official level page](https://overthewire.org/wargames/bandit/bandit14.html)

## Commands

```bash
# on your own machine
scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private .
chmod 600 sshkey.private
ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
cat /etc/bandit_pass/bandit14
```

## Notes

On Bandit we can't connect from localhost:

<img width="944" alt="Level 13 screenshot" src="../images/22_20260127120936.png" />

So we need to copy the private key to our Kali Linux machine and connect from outside:

<img width="935" alt="Level 13 screenshot" src="../images/23_20260127121303.png" />

Before we use the key to connect, only our own user may be allowed to read it:

```bash
chmod 600 sshkey.private
```

**Why `600`?**

- **6**: you (the owner) can **read** and **write**.
- **0**: the group can do **nothing**.
- **0**: others can do **nothing**.

```bash
ssh -i sshkey.private -p 2220 user@host
```

After that we have permission to read the file:

<img width="440" alt="Level 13 screenshot" src="../images/24_20260127203816.png" />

## Cheat sheets

- [Networking](../CheatSheets/networking.md)

---

[← Level 12](bandit-level-12.md) | [All levels](../README.md#levels) | [Level 14 →](bandit-level-14.md)
