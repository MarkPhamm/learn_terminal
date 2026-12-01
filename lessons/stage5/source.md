# `source`: apply changes right now

## The puzzle

You edit your rc file. You go back to your window. Nothing changed. Why?

Your shell read the rc file **once**, when the window opened. Editing the file afterwards does not make an open window reread it. It is like changing a recipe after the cake is in the oven.

## Two ways to fix it

### 1. Open a new window

Every new window reads the file from the top. This always works.

### 2. `source` the file

`source` tells the shell: "read this file again, right now, and run its lines in this window".

```bash
$ source ~/.zshrc      # Mac (zsh)
$ source ~/.bashrc     # WSL (bash)
```

Which file is yours? Run `echo $SHELL`. `/bin/zsh` means `~/.zshrc`. `/bin/bash` means `~/.bashrc`.

A shorter form with a dot does the same thing:

```bash
$ . ~/.zshrc
```

(There is a space between the dot and the `~`.)

Before you edit your rc file, make a backup: `cp ~/.zshrc ~/.zshrc.bak` on Mac, or `cp ~/.bashrc ~/.bashrc.bak` on WSL.

## What `source` does and does not do

- It **adds** and **changes** things: new aliases, new variables, a longer PATH.
- It does **not forget** things you deleted. If you removed an alias from the file, it is still alive in the old window. Open a new window, or run `unalias NAME`.
- Running `source` twice is safe. But if your file has `export PATH="$HOME/tl-bin:$PATH"`, each `source` adds the folder to PATH once more (a longer, duplicated PATH). It still works.

## The `source` mistake that surprises people

`source` works only on the window you typed it in. Other windows that are already open do not change. They need their own `source`, or must be closed and reopened.

## Mac vs Windows (WSL): how the files are read

| | Mac (zsh) | WSL (bash) |
|--|-----------|------------|
| File for settings | `~/.zshrc` | `~/.bashrc` |
| Read when | each new window | each new window |
| Other files that exist | `~/.zprofile` (once per login) | `~/.profile`, `~/.bash_profile` |

On Ubuntu, `~/.profile` runs `~/.bashrc` for you, so putting your settings in `~/.bashrc` is right. Installers sometimes tell you to edit `~/.zprofile` (Mac) or `~/.profile` (WSL). That also works. For this course, stick to the files in the table above.

## Check your work

After `source`, ask the shell what it knows:

```bash
$ alias tl
$ echo $LEARN_TERMINAL_NAME
$ echo $PATH | tr ':' '\n' | head -3
$ which learn-hello
```

## If something goes wrong

- **The terminal prints errors on startup:** you have a typo in the rc file. Fix it with `nano`, or restore the backup (`cp ~/.zshrc.bak ~/.zshrc` on Mac, `cp ~/.bashrc.bak ~/.bashrc` on WSL), then open a new window.
- **`source: no such file or directory`:** wrong name. Check `ls -a ~ | grep rc`.
- **A `source` seems to do nothing:** nothing in the file changed. Check with `cat` or `tail`.

This lesson has no exercise. Press `n` to continue to the next stage.
