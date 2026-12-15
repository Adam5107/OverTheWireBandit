# OverTheWire Bandit Level 20 → Level 21 Walkthrough

**Goal:** `suconnect` connects to a port you choose on localhost, reads a line and, if it is the current password, sends back the next one.

[Official level page](https://overthewire.org/wargames/bandit/bandit21.html)

## Commands

```bash
# terminal 1
nc -lvp <free port>
# terminal 2
./suconnect <free port>
# back in terminal 1, type the current password
```

## Notes

My mistake was trying to connect to a port that was already in use. I needed to choose a port that is not in use, and **listen** on it, not connect to it, because the other command is the one that connects:

<img width="949" alt="Level 20 screenshot" src="../images/33_20260131161139.png" />

So the first step is to find which ports are not in use:

<img width="578" alt="Level 20 screenshot" src="../images/34_20260131161300.png" />

After that we start listening on the port with netcat, connect to it, then send the password of the current level and get the one for the next level:

<img width="394" alt="Level 20 screenshot" src="../images/35_20260131161514.png" />

<img width="334" alt="Level 20 screenshot" src="../images/36_20260131161551.png" />

## Cheat sheets

- [Setuid binaries](../CheatSheets/setuid.md)
- [Job control](../CheatSheets/job-control.md)
- [Networking](../CheatSheets/networking.md)

---

[← Level 19](bandit-level-19.md) | [All levels](../README.md#levels) | [Level 21 →](bandit-level-21.md)
