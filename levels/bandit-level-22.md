# OverTheWire Bandit Level 22 → Level 23 Walkthrough

**Goal:** Another cron job. Read its script and work out where it writes the password.

[Official level page](https://overthewire.org/wargames/bandit/bandit23.html)

## Commands

```bash
cat /etc/cron.d/cronjob_bandit23
cat /usr/bin/cronjob_bandit23.sh
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
cat /tmp/<that hash>
```

## Notes

<img width="734" alt="Level 22 screenshot" src="../images/39_20260201101506.png" />

So I needed to build the same output the script gets from `whoami` when it runs as user `bandit23`:

<img width="731" alt="Level 22 screenshot" src="../images/40_20260201101636.png" />

## Cheat sheets

- [Cron](../CheatSheets/cron.md)
- [Bash scripting](../CheatSheets/bash-scripting.md)

---

[← Level 21](bandit-level-21.md) | [All levels](../README.md#levels) | [Level 23 →](bandit-level-23.md)
