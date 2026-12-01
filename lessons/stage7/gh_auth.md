# The GitHub CLI: `gh`

## What is `gh`?

`git` works with your code history. **`gh`** is a separate tool that talks to the GitHub website for you: create repos, open pull requests, check issues, all from the terminal. It also logs you in once, so Git and GitHub work together smoothly.

## Install

**Mac:**

```bash
brew install gh
```

**WSL (Ubuntu), quick way:**

```bash
sudo apt update
sudo apt install -y gh
```

Then check the version: `gh --version`. Ubuntu's own package can be **old** (Ubuntu 22.04 ships a very old `gh`, and `gh auth login` may be missing features). If the version is older than about 2.40, or `gh` is not found, use GitHub's official apt repository instead. These are the steps from [cli.github.com](https://github.com/cli/cli/blob/trunk/docs/install_linux.md):

```bash
(type -p wget >/dev/null || (sudo apt update && sudo apt install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
	&& out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
	&& cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& sudo mkdir -p -m 755 /etc/apt/sources.list.d \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y
```

What it does, in plain words: it downloads GitHub's signing key (so apt can check the downloads are real), adds GitHub's package list to your system, and installs `gh` from there. The `\` at the end of a line means "the command continues on the next line".

> **Security note.** This command gives `sudo` power to a long script. Copy it only from the official page, [cli.github.com](https://cli.github.com), never from a chat or video comment. Same rule as `curl | sh`: official URLs only.

## Log in

```bash
gh auth login
```

It asks a few questions. Use the arrow keys and Enter:

1. **Where do you use GitHub?** `GitHub.com`
2. **Preferred protocol for Git operations?** `SSH` (you have a key already). If it offers to upload a key, pick your existing `id_ed25519.pub`.
3. **Title for your SSH key?** Press Enter.
4. **How would you like to authenticate?** `Login with a web browser`.
5. It shows a **one-time code**. Copy it, press Enter, and the browser opens. Paste the code there and click authorize.

On WSL the browser may not open by itself. Open the URL it prints (`github.com/login/device`) in Windows, and enter the code.

## Check

```bash
gh auth status
```

You want `Logged in to github.com account <your-name>`.

## Common mistakes

- **Pasted a token into the prompt by mistake.** Use "Login with a web browser". Never share a token.
- **The code expired.** Run `gh auth login` again. The code lasts a few minutes.
- **`gh: command not found` after the install.** Open a new tab.

Press `n` and do the exercise.
