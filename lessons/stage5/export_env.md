# Environment variables: `export`

## What is a variable?

A **variable** is a named box that holds a piece of text. You create one with `NAME=value` (no spaces around `=`) and read it with a `$` in front:

```bash
$ GREETING=hello
$ echo $GREETING
hello
```

## What is an environment variable?

A plain variable lives only inside your shell. Programs that your shell starts cannot see it.

An **environment variable** is one you have **exported**. The word `export` shares it with every program started from that shell. This is how tools find out your settings: your editor, your home folder, your API keys, your `PATH` (previous lesson).

```bash
$ export LEARN_TERMINAL_NAME="Sam"
```

You can see the difference by asking a child program:

```bash
$ GREETING=hello
$ sh -c 'echo "child sees: $GREETING"'
child sees:
$ export GREETING
$ sh -c 'echo "child sees: $GREETING"'
child sees: hello
```

Before `export` the child sees nothing. After it, the child sees the value. You can also do both at once: `export GREETING=hello`.

## Variables you already have

```bash
$ echo $HOME       # your home folder
$ echo $USER       # your username
$ echo $SHELL      # your shell
$ env              # print every environment variable
```

Names are CAPITAL letters with underscores by convention.

## Keep it: write it in your rc file

Like aliases, an exported variable is forgotten when the window closes. To keep it, put the line in your rc file.

## Step 1: back up (always first)

| `echo $SHELL` | Your rc file | Used on |
|---------------|--------------|---------|
| `/bin/zsh` | `~/.zshrc` | Mac |
| `/bin/bash` | `~/.bashrc` | WSL |

```bash
$ cp ~/.zshrc ~/.zshrc.bak      # Mac
$ cp ~/.bashrc ~/.bashrc.bak    # WSL
```

If `cp` says "No such file", run `touch ~/.zshrc` (or `~/.bashrc`) first.

## Step 2: add the line

```bash
$ echo 'export LEARN_TERMINAL_NAME="Sam"' >> ~/.zshrc      # Mac
$ echo 'export LEARN_TERMINAL_NAME="Sam"' >> ~/.bashrc     # WSL
```

Single quotes outside, double quotes inside. Two arrows `>>`.

## Step 3: load it and check

```bash
$ source ~/.zshrc      # Mac
$ source ~/.bashrc     # WSL
$ echo $LEARN_TERMINAL_NAME
Sam
```

## Quotes matter

| You write | Result |
|-----------|--------|
| `export NAME=Sam Lee` | Error. The space splits it. |
| `export NAME="Sam Lee"` | Works. Quote values with spaces. |
| `export NAME = "Sam"` | Error. No spaces around `=`. |

## Secrets

Real tools read secrets such as API keys from environment variables. Never put a real password in a file that you share or upload to GitHub. Your rc file stays on your computer, but do not paste it in public.

## Common mistakes

- **Spaces around `=`.**
- **Forgot `export`.** The variable works in your shell but not in programs you start.
- **Wrong file** for your shell. Check `echo $SHELL`.
- **Dollar sign when setting.** Write `NAME=Sam`, not `$NAME=Sam`. Use the `$` only when reading.
- **Not seeing it in another window.** That window started before you saved the file. Open a new one, or run `source`.

Ready? Press `n` and open the exercise.
