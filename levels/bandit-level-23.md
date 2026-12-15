# OverTheWire Bandit Level 23 → Level 24 Walkthrough

**Goal:** The cron job for `bandit24` runs every script placed in `/var/spool/bandit24/foo` and then deletes it. Write a script that copies the password somewhere you can read it.

[Official level page](https://overthewire.org/wargames/bandit/bandit24.html)

## Commands

```bash
mkdir /tmp/<your folder>
chmod 777 /tmp/<your folder>
cat > /tmp/<your folder>/get.sh <<'EOF'
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/<your folder>/pass
EOF
chmod 777 /tmp/<your folder>/get.sh
cp /tmp/<your folder>/get.sh /var/spool/bandit24/foo/
# wait up to a minute
cat /tmp/<your folder>/pass
```

## Notes

<img width="721" alt="Level 23 screenshot" src="../images/41_20260202102847.png" />

**Line-by-line explanation of `cronjob_bandit24.sh`**

1. **`myname=$(whoami)`**: the cron job runs as `bandit24`, so this variable becomes `bandit24`.
2. **`cd /var/spool/"$myname"/foo`**: the script moves into `/var/spool/bandit24/foo`. This is the "drop zone" where you put your payload.
3. **`for i in * .*;`**: it loops over **every file** in that directory, hidden ones included.
4. **`owner="$(stat --format "%U" "./$i")"`**: it checks who owns the current file.
5. **`if [ "${owner}" = "bandit23" ]`**: **the vulnerability.** If the file is owned by you (`bandit23`), the condition is true.
6. **`timeout -s 9 60 "./$i"`**: **the execution.** The script, running as `bandit24`, runs your file, with a 60-second limit.
7. **`rm -rf "./$i"`**: **the cleanup.** Right after that it deletes the file, whether it worked or not.

**How to beat this level**

You (`bandit23`) can't read the `bandit24` password directly. But because `bandit24` runs this script, anything it runs has `bandit24`'s permissions.

1. **Create a script** in a temporary folder that copies the password somewhere you can read, for example `cat /etc/bandit_pass/bandit24 > /tmp/<your folder>/pass`.
2. **Make it executable:** `chmod 777` on the script.
3. **Make the output writable:** the folder (or output file) must be writable by everyone so `bandit24` can write to it.
4. **Copy it to the spool:** copy your script into `/var/spool/bandit24/foo`.
5. **Wait:** within a minute the cron job runs your script, copies the password and deletes your script.
6. **Read the password** from your output file.

## Cheat sheets

- [Cron](../CheatSheets/cron.md)
- [Bash scripting](../CheatSheets/bash-scripting.md)

---

[← Level 22](bandit-level-22.md) | [All levels](../README.md#levels) | [Level 24 →](bandit-level-24.md)
