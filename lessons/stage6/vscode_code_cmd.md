# VS Code and the `code` command

## Why a code editor?

Terminal tools like `nano` are fine for small edits. For real projects you want a proper editor. **Visual Studio Code** (VS Code) is free and used by most data and software engineers. The other learn_* courses use it too.

The magic trick is the **`code` command**. In a terminal, `code .` opens the current folder (`.` means "here") in VS Code. No clicking through menus.

## Mac

VS Code does not add `code` to your PATH on its own. You do it once from inside VS Code.

1. Download VS Code from [code.visualstudio.com](https://code.visualstudio.com) and drag it into your **Applications** folder. Or use Homebrew: `brew install --cask visual-studio-code`.
2. Open VS Code.
3. Press **Cmd + Shift + P**. This opens the **Command Palette**: a search box for every VS Code action.
4. Type `shell command` and pick **Shell Command: Install 'code' command in PATH**. (Newer versions word it as *Install 'code' and optionally 'copilot' commands in PATH*. Pick that one. You can answer No if it asks about Copilot.)
5. Open a **new** terminal tab and run `code --version`.

## Windows with WSL

The rule: **VS Code is installed on Windows, not inside Ubuntu.** Then a small extension connects the two.

1. Download VS Code for Windows from [code.visualstudio.com](https://code.visualstudio.com). In the installer, keep **Add to PATH** ticked.
2. Open VS Code on Windows. Click the **Extensions** icon in the left bar (four squares). Search for **WSL** (by Microsoft, id `ms-vscode-remote.remote-wsl`) and click Install.
3. Open an **Ubuntu** terminal, go to a folder, and run:

```bash
code .
```

The first time, VS Code downloads a small helper into Ubuntu. Wait a few seconds. VS Code opens, and the bottom-left corner shows a green box that says **WSL: Ubuntu**. That means VS Code is editing your Linux files, and its built-in terminal (Ctrl + `) is an Ubuntu terminal too.

## Check it works

```bash
code --version
```

## Common mistakes

- **`command not found: code` on Mac.** You skipped step 4, or you are in a terminal opened before it. Open a new tab.
- **`command not found: code` in Ubuntu.** VS Code is not installed on Windows yet, or "Add to PATH" was not ticked. Reinstall it with the box ticked, then run `wsl --shutdown` in PowerShell and reopen Ubuntu.
- **Installed VS Code inside Ubuntu.** Do not. Use the Windows version.

Press `n` and do the exercise.
