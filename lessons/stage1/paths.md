# Paths: absolute, relative and the shortcuts `~` `.` `..`

## What is a path?

A **path** is the address of a file or folder. Every command that works with files needs one, so this is the most important idea in stage 1.

There are two kinds.

## Absolute paths: the full address

An **absolute path** starts at the very top of the computer, called the **root** and written `/`. It is like a full postal address: it works no matter where you are standing.

```
/Users/sam/projects/notes.txt
```

On Windows with WSL it looks like this:

```
/home/sam/projects/notes.txt
```

**An absolute path always starts with `/`** (or with `~`, see below). Run `pwd` to see the absolute path of where you are.

## Relative paths: directions from here

A **relative path** starts from the folder you are in right now. It is like saying "two doors down on the left". It does **not** start with `/`.

Say you are in `/Users/sam/projects`:

```bash
$ cat notes.txt
$ cat docs/guide.txt
```

Both are relative: the terminal starts looking in the current folder. The answer depends on where you are, so the same relative path can mean different files in different places.

## The four shortcut names

| Name | Means | Example |
|------|-------|---------|
| `~` | Your **home** folder | `cd ~` |
| `.` | The **current** folder | `./script.sh` |
| `..` | The **parent** folder (one up) | `cd ..` |
| `/` | The **root**, the top of everything | `cd /` |

`~` is a bit special: the shell swaps it for your home folder before the command runs. So `~/projects` is an absolute path:

- on Mac it becomes `/Users/sam/projects`
- on WSL it becomes `/home/sam/projects`

## Chaining `..`

You can chain `..` with `/` to climb several levels:

```bash
$ pwd
/Users/sam/projects/docs/school
$ cd ../..
$ pwd
/Users/sam/projects
```

You can also go up and then down again. From `/Users/sam/projects/docs/school`, to reach `/Users/sam/projects/music`:

```bash
$ cd ../../music
```

Read it as: up, up, then into `music`.

## When does `.` matter?

`.` is "right here". `cat ./notes.txt` and `cat notes.txt` do the same thing. You will see `./` a lot in stage 4, when you run your own scripts.

## Copying a path

Typing long paths is slow and easy to get wrong. Two helpers:

- **Tab** completes names for you.
- **Copy and paste.** Select the text with your mouse, then copy it: **Cmd + C** on Mac, **Ctrl + Shift + C** on Windows Terminal. Paste with **Cmd + V** (Mac) or **Ctrl + Shift + V** (WSL).

On a Mac you can also **drag a folder from Finder into the Terminal window**. The terminal types its full path for you.

## Common mistakes

- **Mixing up `/` at the start.** `cd /documents` means "go to a folder named documents at the very top of the computer". You almost never want that. Use `cd documents`.
- **`~` inside quotes.** `cd "~/projects"` does not work because the shell does not swap `~` inside quotes. Leave the quotes off, or use `$HOME`.
- **Capital letters.** `Projects` and `projects` are different.
- **Backslashes.** On Windows PowerShell paths use `\`. In the Ubuntu terminal and on a Mac they always use `/`.
