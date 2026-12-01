# Mac setup: Terminal, zsh and Xcode tools

This lesson is for Mac users. (Windows users: your version is the next item called `wsl_install`.)

## Open Terminal

Your Mac already has a terminal. It is an app called **Terminal**.

1. Press **Cmd + Space**. This opens Spotlight, the Mac search box.
2. Type `Terminal`.
3. Press **Enter**.

A window opens with a short line of text. That line is your **prompt**. It looks something like this:

```
sam@MacBook-Pro ~ %
```

Your name and computer name will be different. The `~` means you are in your home folder. The `%` means the shell is waiting for you.

**Keep it in the Dock.** You will use Terminal every day. Right-click its icon in the Dock, then choose **Options**, then **Keep in Dock**.

## Your shell is zsh

Since 2019 every new Mac uses a shell called **zsh** (say "zee-shell"). Check it yourself:

```bash
$ echo $SHELL
/bin/zsh
```

`echo` prints text. `$SHELL` is a name the shell fills in with the shell you are using. You should see `/bin/zsh`. If you see `/bin/bash`, you have an older Mac setup. Nearly everything in this course still works.

## Install the Xcode command line tools

Programmers' tools such as `git` and `make` come in a free bundle from Apple called the **Xcode Command Line Tools**. Many things you install later need it.

Run:

```bash
$ xcode-select --install
```

- A popup window appears. Click **Install**, then **Agree**.
- Wait. It downloads a few hundred megabytes and can take several minutes. Do not close the window.
- If a popup says the software is not available or you see `command line tools are already installed`, you are done. Move on.

When it finishes, check that it worked:

```bash
$ xcode-select -p
/Library/Developer/CommandLineTools
```

and:

```bash
$ git --version
git version 2.39.3 (Apple Git-145)
```

Your version number may be different. Any version number is fine.

## Useful Terminal keys

| Keys | What they do |
|------|--------------|
| **Cmd + T** | New tab |
| **Cmd + N** | New window |
| **Cmd + W** | Close the tab |
| **Cmd + K** | Clear the screen |
| **Ctrl + C** | Stop the command that is running |

## Common mistakes

- **`command not found: xcode-select`**: you probably made a typo. It has a dash in the middle: `xcode-select`.
- **Typing a password shows nothing.** Some commands ask for your Mac password. While you type, nothing appears, not even dots. That is a security feature. Type it anyway and press Enter.
- **The popup never appears.** Look for it behind other windows, or run the command again.

Done? Press `n` to continue.
