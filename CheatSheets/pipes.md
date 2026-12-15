# Pipes (`|`) Cheat Sheet

Used in Bandit from level 7 → 8 onward, and almost everywhere after that.

The pipe (`|`) builds a **chain of work**. It connects small commands so that together they do a bigger task.

## The core idea

The pipe takes what one command prints and hands it straight to the next command, as if you had typed it in.

**Formula:** `command_A | command_B`

- **command_A** does its job and produces output.
- **`|`** catches that output and passes it on.
- **command_B** receives the output and works on it.

---

## Everyday examples

### 1. Filtering (the most common use)

You want to list files, but only see the `.jpg` images.

- **Without a pipe:** `ls` shows everything (500 files) and you search with your eyes.
- **With a pipe:**

    ```bash
    ls -la | grep ".jpg"
    ```

    - `ls -la`: lists everything.
    - `grep ".jpg"`: keeps only the lines that contain ".jpg".

### 2. Paging (reading huge files)

You want to read a 10,000-line file, like the `rockyou.txt` password list.

- **Without a pipe:** `cat rockyou.txt` scrolls the whole screen in two seconds. Unreadable.
- **With a pipe:**

    ```bash
    cat rockyou.txt | less
    ```

    - `cat`: opens the file.
    - `less`: lets you move through the content page by page with the arrow keys.

### 3. Counting

You want to know how many files are in a folder.

```bash
ls | wc -l
```

- `ls`: lists the files, one per line.
- `wc -l`: counts the lines it receives (for example `42`).

### 4. Searching your history

You typed a complicated command yesterday and forgot it.

```bash
history | grep "ssh"
```

- `history`: shows your last commands.
- `grep "ssh"`: shows only the ones where you used SSH.

---

This is the Linux philosophy: small tools that each do **one thing** well (list, search, count), which you put together like LEGO with the pipe.
