# uv: Python without the pain

## What is uv?

**Python** is the language used by learn_dbt, learn_airflow and learn_spark. Installing the right Python, and keeping each project's libraries apart, is where many beginners get stuck.

**uv** is one fast tool that does all of it:

| Command | What it does |
|---------|--------------|
| `uv --version` | Shows it is installed |
| `uv python install` | Downloads a Python for you. No system changes, no `sudo` |
| `uv venv` | Makes a **virtual environment**: a private folder of libraries for one project |
| `uv pip install requests` | Installs a Python library into that environment |

You already installed uv in the README to set up this course. This stage makes sure it works, then gets Python.

## Install uv

The official command from [docs.astral.sh/uv](https://docs.astral.sh/uv/getting-started/installation/), the same on Mac and WSL:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

How to read it: `curl` downloads the script (`-LsSf` means: follow redirects, stay quiet, fail loudly). The `|` pipe feeds it straight into `sh`, which runs it.

> **Security note.** `curl ... | sh` runs a script from the internet without you reading it first. Only do this with a URL from the tool's **official** site. Never use one from a random post, chat or video. If you want to read it first, open `https://astral.sh/uv/install.sh` in a browser.

No `curl` on a fresh WSL Ubuntu? Run `sudo apt install -y curl` first.

The installer puts uv in `~/.local/bin` and adds that folder to your PATH in your shell config. **Open a new terminal tab** after it finishes.

## Install Python with uv

```bash
uv python install
```

This downloads the latest Python and keeps it in uv's own folder. Your system Python is not touched. To see Pythons that uv can use:

```bash
uv python list --only-installed
```

## What comes next

uv is the first thing the other courses ask for. When you start **learn_dbt**, **learn_airflow** or **learn_spark**, you will run `uv venv` and `uv pip install ...` right away.

## Common mistakes

- **`command not found: uv`.** The terminal was open before the install. Open a new tab, or run `source ~/.zshrc` (Mac) or `source ~/.bashrc` (WSL).
- **`curl: command not found` (WSL).** `sudo apt install -y curl`.
- **Using `sudo` with the installer.** Do not. uv installs into your home folder.

Press `n` and do the exercise.
