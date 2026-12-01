# SSH keys: a lock and a key for GitHub

## Why not a password?

When you push code to GitHub, GitHub must know it is really you. GitHub no longer accepts passwords for Git. The usual replacement is an **SSH key**.

An SSH key is a **pair** of two files:

| File | Name | What it is | Share it? |
|------|------|------------|-----------|
| `~/.ssh/id_ed25519.pub` | **public key** | Like a padlock. You hand copies to GitHub. | Yes |
| `~/.ssh/id_ed25519` | **private key** | The only key that opens the padlock. It never leaves your computer. | **NEVER** |

> **Security: never share the private key.** Not in chat, not in an email, not in a GitHub repo, not in a screenshot. Anyone who has it can act as you on GitHub. The file that ends in `.pub` is the safe one. If you ever leak the private one, delete the key on GitHub (Settings, SSH and GPG keys) and make a new pair.

(**SSH** stands for *Secure Shell*. It is a safe way for two computers to talk. **ed25519** is the name of a modern, short, strong kind of key.)

## Make a key pair

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

- `-t ed25519` picks the key type.
- `-C "..."` adds a comment (a label) inside the public key. Use your email.

It asks three questions:

1. **`Enter file in which to save the key`.** Press **Enter** to accept the default `~/.ssh/id_ed25519`.
2. **`Enter passphrase`.** A passphrase locks the private key, like a password on the key itself. It is safer, but you type it (or let your Mac's keychain remember it). Press Enter twice to leave it empty.
3. The key is made, and a small drawing (the *randomart*) is printed.

> **Careful:** if it says `/home/you/.ssh/id_ed25519 already exists. Overwrite (y/n)?`, answer **`n`**. You already have a key, and overwriting destroys it. Use the one you have.

## Look at the result

```bash
ls ~/.ssh
cat ~/.ssh/id_ed25519.pub
```

The `.pub` file is one long line that starts with `ssh-ed25519`. This is safe to show. **Do not `cat` the file without `.pub`.**

## Let the system remember the key (agent)

The **ssh-agent** is a small helper that holds your unlocked key so you do not retype the passphrase. It matters only if you set a passphrase.

**Mac** (keeps the passphrase in your Keychain):

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

To make the Mac load it automatically, create or edit `~/.ssh/config` and add:

```
Host github.com
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

**WSL / Ubuntu:**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

## Common mistakes

- **Sharing the wrong file.** Only `id_ed25519.pub` is ever copied or pasted.
- **Overwriting an old key** by answering `y`.
- **Wrong folder permissions.** SSH refuses keys that others can read. If it says `UNPROTECTED PRIVATE KEY FILE`, run `chmod 600 ~/.ssh/id_ed25519` (remember chmod?).

Press `n` and do the exercise.
