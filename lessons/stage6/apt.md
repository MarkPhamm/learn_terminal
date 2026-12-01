# apt: an app store for the terminal (Ubuntu / WSL)

## What is a package manager?

On your phone you install apps from an app store. A **package manager** is the same idea for the terminal: one command downloads a tool, puts it in the right place, and keeps it up to date. (A **package** is a tool that someone bundled so it is easy to install.)

On Ubuntu the package manager is **apt**.

| Command | What it does |
|---------|--------------|
| `sudo apt update` | Refreshes the list of available packages |
| `sudo apt install tree` | Installs a package called `tree` |
| `sudo apt upgrade` | Updates what you installed |
| `sudo apt remove tree` | Removes a package |

## What is `sudo`?

`sudo` means "run this one command as the administrator". Installing software changes the whole system, so Linux asks for your password first. Type your Ubuntu password. **You will not see any characters while you type.** That is normal. Press Enter.

Use `sudo` only when a guide tells you to, and only with commands you understand.

## `update` first, then `install`

`apt update` does **not** install anything. It only downloads the latest list of what exists. Always run it before you install, or apt may say `Unable to locate package`.

## Two tools you will use a lot

- **`tree`** draws a folder as a tree, so you see everything inside it at once.
- **`jq`** reads and filters JSON, a common format for data. You will meet it again in the data courses.

```bash
sudo apt update
sudo apt install tree jq
```

Add `-y` (`sudo apt install -y tree jq`) to skip the "Do you want to continue? [Y/n]" question.

## Common mistakes

- **`Unable to locate package`**: you forgot `sudo apt update`.
- **`Permission denied` or `are you root?`**: you forgot `sudo`.
- **`Could not get lock`**: another apt is still running. Wait a minute and try again.
- **Password does not seem to type**: it does. Terminals hide passwords on purpose.

Next, press `n` and do the exercise.
