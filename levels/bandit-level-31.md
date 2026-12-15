# OverTheWire Bandit Level 31 → Level 32 Walkthrough

**Goal:** Clone the `bandit31-git` repository and push a file called `key.txt` with the text it asks for.

[Official level page](https://overthewire.org/wargames/bandit/bandit32.html)

## Commands

```bash
git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo
cd repo
echo 'May I come in?' > key.txt
git add -f key.txt
git commit -m "Add key.txt"
git push origin master
```

## Notes

<img width="524" alt="Level 31 screenshot" src="../images/53_20260203105110.png" />

Here we have a `.gitignore` that filters out some files so they are not pushed.

So we use a command that forces Git to add a file with the `.txt` extension:

<img width="626" alt="Level 31 screenshot" src="../images/54_20260203105600.png" />

<img width="586" alt="Level 31 screenshot" src="../images/55_20260203105630.png" />

Every time you save a snapshot (commit) in Git, it stamps it with the author's **name** and **email**. Since this is the first time you are running Git on this machine, you haven't set this "identity card" yet:

<img width="574" alt="Level 31 screenshot" src="../images/56_20260203105757.png" />

## Cheat sheets

- [Git](../CheatSheets/git.md)

---

[← Level 30](bandit-level-30.md) | [All levels](../README.md#levels) | [Level 32 →](bandit-level-32.md)
