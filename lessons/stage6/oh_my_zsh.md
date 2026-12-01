# Oh My Zsh: themes and plugins (Mac, optional)

**This lesson is optional.** There is no exercise. Your terminal already works. Oh My Zsh just makes it prettier and a bit friendlier. Skip it if you like your terminal as it is.

## What is it?

**Oh My Zsh** is a free add-on for zsh. It gives you two things:

- **Themes** change what your prompt looks like (the text before your cursor). Some show the current Git branch.
- **Plugins** add shortcuts and features, for example short aliases for Git commands.

## Warning: it rewrites `~/.zshrc`

You learned in stage 5 that `~/.zshrc` holds your aliases, exports and PATH changes. The Oh My Zsh installer **replaces** that file with its own template. Oh My Zsh saves your old one as `~/.zshrc.pre-oh-my-zsh`, but do not count on it. **Make your own backup first:**

```bash
cp ~/.zshrc ~/.zshrc.bak
```

After the install, open the backup and copy back the lines you still need (your aliases, `export` lines, PATH lines) to the **bottom** of the new `~/.zshrc`. Then run `source ~/.zshrc`.

## Install

Use only the command from the official site, [ohmyz.sh](https://ohmyz.sh):

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

> **Security note.** This downloads a script and runs it at once. Only do this with a URL from the tool's official site. Never paste a command like this from a random message or video comment.

The installer may ask if you want to make zsh your default shell. On a Mac it already is, so answer `Y` or press Enter.

## Themes

Open `~/.zshrc` in any editor (`nano ~/.zshrc` works). Find this line near the top:

```bash
ZSH_THEME="robbyrussell"
```

Change the name between the quotes, then run `source ~/.zshrc`. Good starting points: `robbyrussell` (the default), `agnoster` (needs a special font), `random` (a surprise each time you open a terminal). The full list with screenshots is on the Oh My Zsh wiki.

## Plugins

Plugins are listed in `~/.zshrc`:

```bash
plugins=(git)
```

The `git` plugin is on by default. It adds short aliases such as `gst` for `git status`. Two popular extras need a download first:

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

Then add them to the list (separated by spaces, not commas):

```bash
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

- `zsh-autosuggestions` shows a grey hint of a past command as you type. Press the **Right arrow** to accept it.
- `zsh-syntax-highlighting` colors a command green when it is valid and red when it is not.

Run `source ~/.zshrc` to try them.

## How to undo it

```bash
uninstall_oh_my_zsh
```

Or put your backup back: `cp ~/.zshrc.bak ~/.zshrc`.

## Common mistakes

- **Your aliases disappeared.** They are in your backup. Copy them to the bottom of `~/.zshrc`.
- **Strange symbols in the prompt.** The theme needs a special font. Switch back to `robbyrussell`.
- **Plugin "not found" at startup.** You added it to `plugins=(...)` but did not `git clone` it, or you used commas.

Press `n` to continue.
