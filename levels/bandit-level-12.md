# OverTheWire Bandit Level 12 → Level 13 Walkthrough

**Goal:** `data.txt` is a hexdump of a file that has been compressed many times.

[Official level page](https://overthewire.org/wargames/bandit/bandit13.html)

## Commands

```bash
mkdir /tmp/<your folder>
cp data.txt /tmp/<your folder>/
cd /tmp/<your folder>
xxd -r data.txt > data
file data
mv data data.gz && gzip -d data.gz     # if file says gzip
mv data data.bz2 && bzip2 -d data.bz2  # if file says bzip2
tar -xf data                           # if file says tar archive
# repeat "file" and the matching step until you get ASCII text
```

## Notes

We can make a directory in `/tmp` with this command:

<img width="383" alt="Level 12 screenshot" src="../images/15_20260125131349.png" />

Or like this (in a working directory we have more permissions to create and modify files):

<img width="891" alt="Level 12 screenshot" src="../images/16_20260125131659.png" />

<img width="638" alt="Level 12 screenshot" src="../images/17_20260126175058.png" />

After that we need a command to see the type of the file: `file <file name>`.

The file is a hexdump, so we need to reverse it and save it to a file:

<img width="958" alt="Level 12 screenshot" src="../images/18_20260126175513.png" />

Then we see the file is compressed with gzip, so we need to decompress it, but before that we need to change the extension to `.gz`:

<img width="959" alt="Level 12 screenshot" src="../images/19_20260126175756.png" />

The same thing with the bzip2-compressed file:

<img width="944" alt="Level 12 screenshot" src="../images/20_20260126180327.png" />

After that we see another type of file, a tar archive, so we do the same steps but instead of decompressing we extract the file:

<img width="479" alt="Level 12 screenshot" src="../images/21_20260126180951.png" />

And we repeat the same steps until we find an ASCII file that contains the password.

## Cheat sheets

- [Text processing](../CheatSheets/text-processing.md)

---

[← Level 11](bandit-level-11.md) | [All levels](../README.md#levels) | [Level 13 →](bandit-level-13.md)
