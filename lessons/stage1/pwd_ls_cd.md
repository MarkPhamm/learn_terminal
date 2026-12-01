# Navigate: `pwd`, `ls` and `cd`

## The terminal is a text-only file explorer

You already know how to move around your computer with Finder (Mac) or File Explorer (Windows): you double-click folders to open them and look at what is inside.

The terminal does the same thing, but with typed commands instead of clicks. At every moment the terminal is "standing" inside exactly one folder. That folder is called the **current directory** or **working directory**. (*Directory* is just another word for *folder*.)

Three commands let you find out where you are, look around, and move:

| Command | What it does | Think of it as |
|---------|--------------|----------------|
| `pwd`   | Prints where you are right now | "Where am I?" |
| `ls`    | Lists what is inside the current folder | "What is here?" |
| `cd`    | Changes to another folder | "Go there." |

## How to read the examples

Lines that start with `$` show something you type. **Do not type the `$`**, it is just the prompt. The lines under it are what the terminal prints back.

Press **Enter** after every command to run it.

## `pwd` — where am I?

```bash
$ pwd
/Users/sam/projects
```

The answer is a **path**: a list of folders separated by `/`. Read it from left to right: start at the top (`/`), go into `Users`, then `sam`, then `projects`.

On Windows with WSL the path looks like `/home/sam/projects`. Same idea.

## `ls` — what is here?

```bash
$ ls
photos    documents    music    notes.txt
```

You see the names of the files and folders inside the current folder. `ls` only looks. It never changes anything.

## `cd` — go into a folder

```bash
$ cd documents
$ pwd
/Users/sam/projects/documents
```

`cd` is followed by the name of a folder that you can see in `ls`. If the command works, it prints nothing. That is normal. The terminal only speaks up when something goes wrong. To check, run `pwd`.

You can go down several folders in one go by separating them with `/`:

```bash
$ cd documents/school
```

## Going back up

Every folder has a parent folder, the one it lives inside. The special name `..` (two dots) means "the parent folder":

```bash
$ pwd
/Users/sam/projects/documents/school
$ cd ..
$ pwd
/Users/sam/projects/documents
```

Three more shortcuts to remember:

| Command | Where it takes you |
|---------|--------------------|
| `cd ..` | One folder up |
| `cd ~`  | Your home folder (`~` is called "tilde") |
| `cd`    | Same as `cd ~`. Lost? Type this. |

## Two tricks that save lots of typing

- **Tab completion.** Type the first few letters of a name and press **Tab**. The terminal finishes the name for you. Press Tab twice to see all the options.
- **Up arrow.** Press the **Up arrow** key to bring back the previous command. Press it again to go further back.

## Common mistakes

- **`cd: no such file or directory`**: you misspelled the name, or the folder is not inside the current folder. Run `ls` to see what is really there.
- **`cd: not a directory`**: you tried to `cd` into a file. You can only `cd` into folders.
- **Spaces in names.** `cd my folder` does not work because the terminal thinks `folder` is a second thing. Use Tab completion, or put quotes around the name: `cd "my folder"`.
- **Capital letters matter.** `Documents` and `documents` are different names.
- **Lost?** Run `pwd` to see where you are, or `cd ~` to go home.

Ready? Press `n` in the course window, then open the exercise page and try it for real.
