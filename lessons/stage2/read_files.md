# Read files: `cat`, `less`, `head` and `tail`

## Why read files in the terminal?

Logs, settings, data files and code are all text files. Reading them in the terminal is faster than opening an app. You have four tools. Each fits a different size of file.

| Command | Best for | What it does |
|---------|----------|--------------|
| `cat` | Short files | Prints the whole file at once |
| `less` | Long files | Opens a scrollable viewer |
| `head` | The beginning | Prints the first lines |
| `tail` | The end | Prints the last lines |

## `cat`: print everything

```bash
$ cat poem.txt
Roses are red,
Terminals are black,
```

`cat` can also show line numbers:

```bash
$ cat -n poem.txt
     1  Roses are red,
     2  Terminals are black,
```

For a very long file `cat` scrolls past in a blur and you only see the end. Use something else.

## `less`: scroll through a long file

```bash
$ less server.log
```

`less` takes over the window. You are now *inside* `less`, not at the prompt. Keys:

| Key | What it does |
|-----|--------------|
| **Space** or **Page Down** | Next page |
| **b** | Previous page |
| **Down / Up arrows** | One line at a time |
| **/word** then **Enter** | Search for `word`. Press **n** for the next match |
| **q** | **Quit.** Back to the prompt |

If the terminal seems stuck after you opened a file, press **q**.

## `head` and `tail`: the start and the end

```bash
$ head server.log
```

prints the first 10 lines. `tail server.log` prints the last 10 lines. Choose how many with `-n`:

```bash
$ head -n 3 server.log
$ tail -n 1 server.log
```

`tail -n 1` is "just the last line". `head -n 1` is "just the first line".

For log files that are still being written, `tail -f server.log` follows the file and shows new lines as they appear. Press **Ctrl + C** to stop it.

## Mac vs WSL

All four commands work the same in zsh (Mac) and bash (WSL). Nothing to remember here. In both, press **q** to leave `less`.

## Common mistakes

- **Stuck inside `less`.** Press **q**. Do not close the window.
- **`cat` on a huge file.** If the screen floods with text, press **Ctrl + C** to stop it. Next time use `less` or `head`.
- **Binary files.** `cat` on a picture or a program prints garbage. Only use these tools on text.
