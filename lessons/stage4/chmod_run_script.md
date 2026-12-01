# Permissions: `chmod` and running scripts

## What is a script?

A **script** is a text file full of terminal commands. Instead of typing five commands every day, you save them in one file and run the file. Script files usually end in `.sh` ("shell").

## Why "permission denied"?

Every file has **permissions**: rules about who may do what with it. There are three things you can do:

| Letter | Permission | Meaning |
|--------|------------|---------|
| `r` | read | You may open and read it |
| `w` | write | You may change it |
| `x` | execute | You may **run** it as a program |

A new text file is not allowed to run. This stops you from running something by accident. To run a script you must switch on `x` yourself.

## See permissions: `ls -l`

```bash
$ ls -l script.sh
-rw-r--r--  1 sam  staff  170 Dec  1 10:00 script.sh
```

The first column is the permissions. Ignore the first dash. Then read it in three groups of three letters:

```
- rw- r-- r--
  |   |   |
  |   |   others (everyone else): read only
  |   group: read only
  owner (you): read and write
```

A dash `-` means "not allowed". Here nobody has an `x`, so nobody can run the file.

## Turn on `x`: `chmod`

`chmod` means "change mode".

```bash
$ chmod +x script.sh
$ ls -l script.sh
-rwxr-xr-x  1 sam  staff  170 Dec  1 10:00 script.sh
```

Now there are `x` letters. The file can run.

### The number version

You will also see `chmod 755 script.sh`. Each digit is one group (owner, group, others). Add up: read = 4, write = 2, execute = 1.

| Number | Letters | Meaning |
|--------|---------|---------|
| `7` | `rwx` | 4 + 2 + 1: everything |
| `5` | `r-x` | 4 + 1: read and run |
| `6` | `rw-` | 4 + 2: read and write |
| `4` | `r--` | read only |

So `755` means: owner can do everything, everyone else can read and run. `644` is a normal text file. For this course, `chmod +x` and `chmod 755` give the same result.

## Run a script: `./`

```bash
$ ./script.sh
```

Why the `./`? The `.` means "this folder". Typing just `script.sh` would make the terminal search its list of known programs (you will learn about it in the next lesson) and it will not find your file. `./script.sh` says "the file called script.sh, in this exact folder".

## Error messages: Mac vs Windows (WSL)

If you forget `chmod`, the error differs on each system. Both mean the same thing:

| System | What you see |
|--------|--------------|
| Mac (zsh) | `zsh: permission denied: ./script.sh` |
| WSL (bash) | `bash: ./script.sh: Permission denied` |

If you forget the `./`:

| System | What you see |
|--------|--------------|
| Mac (zsh) | `zsh: command not found: script.sh` |
| WSL (bash) | `script.sh: command not found` |

## Check the mode with a number

The number form is handy for checking. The command differs:

```bash
# Mac
$ stat -f "%Lp" script.sh
755

# WSL / Linux
$ stat -c "%a" script.sh
755
```

## The first line: `#!`

Open a script with `cat`. The first line is often `#!/usr/bin/env bash`. It is called a **shebang**. It tells the system which program should read the rest of the file. You do not need to change it.

## Common mistakes

- **`Permission denied`**: you forgot `chmod +x`.
- **`command not found`**: you forgot `./` in front of the name.
- **`chmod: script.sh: No such file or directory`**: wrong folder. Run `pwd` and `ls`.
- **Do not `chmod 777`** on anything. It lets everyone change the file. It is almost never the right fix.

Ready? Press `n` and open the exercise.
