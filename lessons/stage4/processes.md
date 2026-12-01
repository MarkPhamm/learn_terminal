# Processes: `ps`, `kill`, Ctrl-C and `top`

## What is a process?

When you open a program, your computer starts a **process**: one running copy of that program. Your browser is a process. So is every command you type, while it runs. Most commands run for a split second and finish. Some run for a long time, or forever.

Each process has a number called a **PID** (process ID). The PID is how you point at one process.

## Stop what is running: Ctrl-C

You run a command and it does not come back. The prompt does not appear. Maybe it is a long task, maybe it is stuck.

Press **Ctrl + C** (hold Control, tap C). This politely asks the running command to stop. It works on Mac and WSL, and is the first thing to try.

Try it:

```bash
$ sleep 300
```

`sleep 300` just waits for 300 seconds. The prompt disappears. Press **Ctrl + C**. The prompt returns.

On a Mac this is the **Control** key, not **Cmd**. (Cmd + C copies text, as normal.)

## See processes: `ps`

```bash
$ ps
  PID TTY           TIME CMD
 4210 ttys001    0:00.05 -zsh
 4488 ttys001    0:00.00 ps
```

By itself `ps` only shows the processes in your current window. To see everything running on the computer:

```bash
$ ps aux
```

The same command works on Mac and WSL. `a` = everyone's, `u` = show the user, `x` = include background ones. The output is long. Combine it with `grep` and a pipe (stage 3):

```bash
$ ps aux | grep sleep
sam  5120  0.0  0.0  ... sleep 300
sam  5133  0.0  0.0  ... grep sleep
```

The second line is your `grep` finding itself. Ignore it. The PID is the number in the second column.

A shortcut to get just the PID:

```bash
$ pgrep sleep
5120
```

## Stop a process by PID: `kill`

Open a **second** terminal window. In the first one run `sleep 300` again. In the second:

```bash
$ pgrep sleep
5120
$ kill 5120
```

Back in the first window: it prints `Terminated` and the prompt returns.

`kill` sends a polite "please stop" (signal **TERM**). A stuck program may ignore it. The forceful version cannot be ignored:

```bash
$ kill -9 5120
```

Use `-9` only when a plain `kill` fails. It gives the program no chance to save its work. A shortcut by name:

```bash
$ pkill sleep
```

**Only kill things you started.** Do not kill a PID you do not recognise. It might be part of the system.

## Run in the background: `&`

Put `&` at the end to run a command in the background, so you get your prompt back:

```bash
$ sleep 300 &
[1] 5201
```

`5201` is the PID. You can now keep typing. `jobs` lists background jobs in this window. `kill %1` stops job number 1.

## Watch live: `top`

```bash
$ top
```

`top` is a live dashboard of processes, refreshed every few seconds. Press **q** to quit (on both systems).

| | Mac | WSL (Ubuntu) |
|--|-----|--------------|
| Quit | `q` | `q` |
| Sort by CPU | `top -o cpu` | `top` (default), or press `P` |
| Sort by memory | `top -o mem` | press `M` |
| Friendly alternative | **Activity Monitor** app | `htop` (install it in stage 6) |

On WSL, `top` only shows Linux processes. Windows programs are not in the list. Use Task Manager (Ctrl + Shift + Esc) for those.

## Cheat sheet

| I want to... | Type |
|--------------|------|
| Stop the command running now | **Ctrl + C** |
| See all processes | `ps aux` |
| Find a PID by name | `pgrep NAME` |
| Stop a process | `kill PID` |
| Stop one that will not stop | `kill -9 PID` |
| Watch the computer live | `top`, then `q` |

## Common mistakes

- **Using Cmd + C on Mac** to stop a command. It is **Control** + C.
- **`kill: no such process`**: the PID was wrong, or the process already ended. Run `pgrep` again.
- **`kill: operation not permitted`**: the process belongs to another user. Leave it alone.
- **Stuck inside `top`** or another full-screen program: press **q**. If that fails, **Ctrl + C**.
- **Window frozen and Ctrl + C does nothing**: open a second window, find the PID with `ps aux | grep NAME`, and `kill` it. As a last resort, close the window.

This lesson has no exercise. Press `n` to continue.
