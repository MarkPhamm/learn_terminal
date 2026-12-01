# Redirection: `>` and `>>`

## Where does output go?

Every command prints its answer to the screen. That is called its **output**. **Redirection** means "send the output to a file instead".

First a command to practise with. `echo` prints whatever you give it:

```bash
$ echo hello
hello
```

## `>`: write to a file (replaces it)

```bash
$ echo hello > greeting.txt
```

Nothing printed on screen, because the output went into the file. Check it:

```bash
$ cat greeting.txt
hello
```

**Warning:** `>` **replaces** everything in the file. If `greeting.txt` already had 100 lines, they are all gone. If the file does not exist, `>` creates it.

```bash
$ echo first > a.txt
$ echo second > a.txt
$ cat a.txt
second
```

## `>>`: add to the end of a file

`>>` **appends**: it keeps what is there and adds the new text at the end. If the file does not exist, it creates it.

```bash
$ echo first > a.txt
$ echo second >> a.txt
$ cat a.txt
first
second
```

An easy way to remember: one arrow replaces, two arrows add.

| Symbol | Name | Effect |
|--------|------|--------|
| `>` | redirect | Write to the file, **erasing** old content |
| `>>` | append | Add to the **end**, keeping old content |

## Other commands work too

Any command with output can be redirected:

```bash
$ ls > listing.txt
$ cat part1.txt part2.txt > combined.txt
```

The second one is where `cat` gets its name: it **concatenates** (joins) files. The result is `part1.txt` followed by `part2.txt`.

## Quotes

Put your text in quotes, especially with spaces or special characters:

```bash
$ echo "Tuesday: learned about redirection" >> diary.txt
```

Use **single quotes** `'like this'` if your text contains `!`. In both zsh and bash, `!` followed by a letter inside double quotes can make the shell look for an old command (`event not found`).

## Mac vs WSL

`>` and `>>` behave the same in zsh (Mac) and bash (WSL).

## Common mistakes

- **Using `>` when you meant `>>`.** This erases your file. When you want to keep existing content, always use `>>`. If it matters, copy the file first with `cp`.
- **Redirecting a file into itself.** `cat a.txt > a.txt` empties the file before it is read. Never do this.
- **`zsh: event not found` or `bash: !: event not found`.** The text has a `!` in double quotes. Use single quotes.
- **Nothing appears on screen.** That is expected. The output went into the file. Check it with `cat`.
