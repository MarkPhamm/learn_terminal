# Git: tell it who you are

## What is Git?

**Git** records the history of your project. Every time you save a snapshot (a **commit**), Git stamps it with a name and an email, so a team knows who changed what.

Git does not guess your name. You set it once, and it stays.

## Is Git installed?

```bash
git --version
```

- **Mac:** it came with the Xcode command line tools from setup.
- **WSL:** Ubuntu usually has it. If not: `sudo apt update && sudo apt install -y git`.

## Set your name and email

```bash
git config --global user.name "Sam Lee"
git config --global user.email "sam@example.com"
```

- `git config` changes a Git setting.
- `--global` means "for every project on this computer". It saves to the file `~/.gitconfig` in your home folder.
- Use quotes around the name because it has a space.

**Which email?** Use the one on your GitHub account. If you want to keep it private, GitHub gives you a no-reply address. Find it at github.com/settings/emails, it looks like `12345+yourname@users.noreply.github.com`.

## Read a setting back

```bash
git config --global user.name
git config --global user.email
git config --global --list
```

## One more setting worth having

New repos should start on a branch named `main`, which is what GitHub uses:

```bash
git config --global init.defaultBranch main
```

## Common mistakes

- **Forgot the quotes** around a name with a space: Git stores only the first word.
- **Typos in the email.** Fix by running the same command again. It overwrites.
- **Left out `--global`.** The setting then only applies inside one project, and only if you run it inside one. Run it with `--global`.

Press `n` and do the exercise.
