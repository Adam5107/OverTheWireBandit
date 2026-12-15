# OverTheWire Bandit Level 16 → Level 17 Walkthrough

**Goal:** One port between 31000 and 32000 speaks SSL/TLS and gives the credentials for the next level when you send it the current password.

[Official level page](https://overthewire.org/wargames/bandit/bandit17.html)

## Commands

```bash
nmap -p 31000-32000 localhost
openssl s_client -connect localhost:<port> -quiet
# paste the private key it returns into a file
nano keyy.private
chmod 600 keyy.private
ssh -i keyy.private -p 2220 bandit17@bandit.labs.overthewire.org
cat /etc/bandit_pass/bandit17
```

## Notes

We use this command to see the open ports in this range:

<img width="620" alt="Level 16 screenshot" src="../images/25_20260128094315.png" />

After that we try to connect to each port with this command:

```bash
openssl s_client -connect localhost:port -quiet
```

until one port gives us a credential, which is a private key:

<img width="617" alt="Level 16 screenshot" src="../images/26_20260129152849.png" />

So we copy it into a file with `nano` and change its permissions:

<img width="367" alt="Level 16 screenshot" src="../images/27_20260129153022.png" />

<img width="623" alt="Level 16 screenshot" src="../images/28_20260129153052.png" />

And now we have permission to view the password of the next level:

<img width="742" alt="Level 16 screenshot" src="../images/29_20260129153239.png" />

## Cheat sheets

- [Networking](../CheatSheets/networking.md)

---

[← Level 15](bandit-level-15.md) | [All levels](../README.md#levels) | [Level 17 →](bandit-level-17.md)
