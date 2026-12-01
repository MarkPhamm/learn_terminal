# Hidden files: `ls -la` and dotfiles

## Files that hide

Some files and folders are **hidden**. A normal `ls` skips them. In Unix-style systems (Mac and Linux), **any name that starts with a dot `.` is hidden**:

```
.zshrc    .bashrc    .git    .ssh    .env
```

These are called **dotfiles**. They are hidden because they are settings and housekeeping, not things you open every day. You will meet many of them later: your shell settings live in `.zshrc` (Mac) or `.bashrc` (WSL), and your SSH keys live in a hidden folder called `.ssh`.

Hidden does not mean secret or protected. It only means "do not clutter the normal view".

## Options: changing how a command works

Most commands take **options** (also called **flags**) that change what they do. Options start with a dash and come right after the command name:

```bash
$ ls -a
```

You can combine several one-letter options after a single dash:

```bash
$ ls -la
```

## Useful `ls` options

| Command | What it shows |
|---------|---------------|
| `ls -a` | **All** files, including hidden ones |
| `ls -l` | A **long** list: one file per line with details |
| `ls -la` | Both: long list, including hidden files |
| `ls -lh` | Long list with human-friendly sizes (`4K`, `2M`) |

## Reading `ls -la`

```bash
$ ls -la
total 24
drwxr-xr-x   5 sam  staff   160 Mar  3 10:12 .
drwxr-xr-x  12 sam  staff   384 Mar  3 10:10 ..
-rw-r--r--   1 sam  staff    42 Mar  3 10:12 .hidden_note
-rw-r--r--   1 sam  staff   118 Mar  3 10:11 notes.txt
drwxr-xr-x   3 sam  staff    96 Mar  3 10:12 photos
```

From left to right on each line: permissions, a count, the owner, the group, the size in bytes, the date, and the **name**. You can ignore most of it for now. Two things to learn:

- The first letter is `d` for a **directory** (folder) and `-` for a normal file.
- The first two rows, `.` and `..`, are not real files. They are the shortcuts from the last lesson: this folder, and its parent. They show up in every folder.

Permissions (`rwx`) get their own lesson in stage 4.

## Mac vs WSL: small differences

- On a Mac you may see an extra file named **`.DS_Store`** in folders you opened in Finder. That is a Mac housekeeping file. Ignore it.
- On a Mac, `ls -la` may show an `@` or `+` after the permissions. Those mark extra info. Ignore it.
- In Finder, press **Cmd + Shift + .** (a period) to show or hide hidden files. On Windows, `explorer.exe .` in Ubuntu opens the folder, and Explorer usually shows dotfiles as normal files.

To open the current folder in the file manager, use `open .` on a Mac or `explorer.exe .` on WSL.

## Look inside a hidden folder

Hidden folders work like any other folder. Use `cd` and `ls -la` again:

```bash
$ cd .secrets
$ ls -la
```

Tab completion also works with the dot: type `cd .se` and press **Tab**.

## Common mistakes

- **`ls` shows nothing, but the folder is not empty.** All the files are hidden. Use `ls -la`.
- **`ls - la` with a space.** The option must be glued to the dash: `ls -la`.
- **Wrong order.** The folder name goes last: `ls -la photos`, not `ls photos -la`.
- **`cat` says no such file.** For a dotfile you must type the dot: `cat .hidden_note`, not `cat hidden_note`.
