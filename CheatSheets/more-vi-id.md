# `more`, `vi` and `id` Cheat Sheet

Used in Bandit level 25 → 26 (escaping a restricted shell through `more` and `vi`).

---

## 1. `more` (the reader)

Use it to read long files one page at a time so they don't scroll off the screen.

- **Command:** `more filename.txt`
- **Spacebar:** next page.
- **Enter:** next line.
- **`v`:** opens the file in the `vi` editor (this is the trick for level 25 → 26).
- **`q`:** quit.

---

## 2. `vi` (the editor)

Use it to write or edit text files in the terminal.

- **Command:** `vi filename.txt`

**The 3 keys you must know:**

| Key | Function |
| :--- | :--- |
| **`i`** | **Start typing** (Insert mode). |
| **`Esc`** | **Stop typing** (back to command mode). |
| **`:wq`** | **Save and quit** (write and quit). |

**Quick workflow:**

1. Type `vi file.sh`.
2. Press **`i`** and write your code.
3. Press **`Esc`**, type **`:wq`**, then press **Enter**.

**Getting a shell from `vi`:**

```
:set shell=/bin/bash
:shell
```

---

## 3. `id` (the identity card)

Use it to check **who you are** and which **permissions** (groups) you have. It is the first command to type after getting into a system, to see whether you succeeded.

- **Command:** `id`
- **Output example:** `uid=1000(kali) gid=1000(kali) groups=1000(kali),27(sudo)`

**What the codes mean:**

| Code | Meaning |
| :--- | :--- |
| **uid** | **User ID**. Your own ID. |
| **gid** | **Group ID**. Your primary group. |
| **groups** | **Access list**. All the groups you belong to. |

> **Pro tip:** If you see **`uid=0(root)`**, you have full control of the system.
