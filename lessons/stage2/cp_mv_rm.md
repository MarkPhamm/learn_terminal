# Copy, move and delete: `cp`, `mv` and `rm`

## `cp`: copy

`cp` makes a copy. The pattern is: **`cp` source destination**.

```bash
$ cp report.txt report_backup.txt
```

Now there are two files. The original is untouched.

To copy a file **into a folder**, give the folder as the destination:

```bash
$ cp report.txt archive/
```

To copy a whole folder, add `-r` ("recursive": the folder and everything inside it):

```bash
$ cp -r photos photos_backup
```

## `mv`: move and rename

`mv` has the same pattern: **`mv` source destination**. It **moves** the file, so the original is gone from its old place.

```bash
$ mv todo.txt archive/
```

`mv` is also how you **rename** a file. Renaming is just "moving it to a new name":

```bash
$ mv teh_notes.txt the_notes.txt
```

Folders can be moved and renamed the same way, and you do not need `-r`.

## `rm`: delete

`rm` means "remove". It deletes a file:

```bash
$ rm junk.tmp
```

**There is no trash can and no undo.** The file is gone for good. Be careful.

| Command | What it does |
|---------|--------------|
| `rm file.txt` | Delete a file |
| `rm a.txt b.txt` | Delete several files |
| `rm -i file.txt` | Ask "are you sure?" first. Safe while you learn |
| `rm -r folder` | Delete a folder and everything in it |

Rules to protect yourself:

1. Run `ls` first, so you know what you are deleting.
2. Read the command twice before you press Enter.
3. **Never** run `rm -rf` on a path you are not sure about. `-f` means "force": no questions.
4. If you are unsure, use `rm -i`.

## Wildcards: matching many names

`*` means "anything". `*.tmp` matches every file that ends in `.tmp`:

```bash
$ ls *.tmp
junk1.tmp  junk2.tmp
$ rm *.tmp
```

Always run `ls *.tmp` first, to see what will match before you `rm` it.

## Mac vs WSL

`cp`, `mv` and `rm` work the same on Mac (zsh) and WSL (bash). One difference: if you delete in Finder, files go to the Trash. In the terminal, they go nowhere.

## Common mistakes

- **`cp: photos is a directory (not copied)`** on Mac, or **`cp: -r not specified; omitting directory 'photos'`** on WSL. Copying a folder needs `cp -r`.
- **`mv` over an existing file.** If the destination already exists, `mv` and `cp` replace it silently. Use `cp -i` or `mv -i` to be asked.
- **Source and destination swapped.** The thing you have goes first. The place it goes comes second.
- **A typo in a rename.** `mv a b` with an unknown folder `b` just renames `a` to `b`. Check with `ls` afterwards.
