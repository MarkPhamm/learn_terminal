# Capstone: find the secret

## What you know now

You can already do a lot:

- `pwd` tells you where you are.
- `ls` and `ls -la` show what is in a folder, including hidden files.
- `cd` moves you. `cd ..` goes up, `cd ~` goes home, `cd -` goes back.
- **Absolute** paths start at `/`. **Relative** paths start where you are.
- Tab completes names. The Up arrow brings back the last command.

## The skill that ties it all together

When you are lost in a folder, always do the same loop:

1. `pwd`: where am I?
2. `ls -la`: what is here, including hidden files?
3. `cat FILE`: what does this file say?
4. `cd FOLDER`: go deeper. `cd ..`: go back.

Every real task in the terminal starts with this loop. It is also how people read an unfamiliar project.

## Before the capstone

- Clues in this exercise are in hidden files, so use `ls -la`.
- Clues give directions as **relative paths**. Start from the folder that holds the clue file.
- If you get lost, `cd ~/learn_terminal` takes you back to the course folder, then walk in again.

Ready? Press `n`, then open the exercise page.
