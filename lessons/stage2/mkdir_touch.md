# Make things: `mkdir` and `touch`

## Create folders with `mkdir`

`mkdir` means "make directory" (a directory is a folder). Give it a name:

```bash
$ mkdir projects
$ ls
projects
```

You can make several at once:

```bash
$ mkdir src docs tests
```

## Nested folders with `-p`

If you try to create a folder inside one that does not exist yet, you get an error:

```bash
$ mkdir app/src
mkdir: app: No such file or directory
```

Add `-p` ("parents"). It creates every missing folder along the way:

```bash
$ mkdir -p app/src
```

`-p` is also safe to run twice. If the folder is already there, nothing happens and there is no error.

## Create empty files with `touch`

`touch` makes an empty file. If the file already exists, it only updates the "last changed" time.

```bash
$ touch notes.txt
$ ls
notes.txt
```

You can create several:

```bash
$ touch a.txt b.txt c.txt
```

You can also use a path:

```bash
$ touch app/src/main.py
```

The folder in the path must already exist. `touch` makes files, never folders.

## Spaces in names

The shell uses spaces to separate things. `mkdir my project` makes **two** folders called `my` and `project`. Two fixes:

- Use quotes: `mkdir "my project"`.
- Better: avoid spaces. Use `my_project` or `my-project`. Programmers do this everywhere.

## Check your work

`ls` shows what you made. `ls -R` shows folders and everything inside them, going down all the levels:

```bash
$ ls -R app
src
app/src:
main.py
```

## Mac vs WSL

These commands work the same in zsh and bash. To see the result in a window, run `open .` on a Mac or `explorer.exe .` on WSL.

## Common mistakes

- **`mkdir: cannot create directory 'a/b': No such file or directory`** on Linux, or `mkdir: a: No such file or directory` on Mac. The parent does not exist. Add `-p`.
- **`File exists`.** A folder or file with that name is already there. Pick a new name.
- **Wrong place.** Files appear in the folder you are standing in. Run `pwd` to be sure.
- **Capital letters.** `Docs` and `docs` are different folders.
