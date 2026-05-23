# Basic Git Commands

Check if Git is properly installed.

```bash
git --version
```

Cloning a repository from remote to a local machine.

```bash
git clone https://repository-link
```

`cd` navigates you to a specific location inside your folder.

```bash
cd machine-learning-project
```

`ls` gives the list of files which exist in that folder (only non-hidden).

```bash
ls
```

`ls -a` lists out the hidden files as well. (Example: `.git`)

```bash
ls -a
```

Clear commands in terminal.

```bash
clear
```

Display the status of the code.

```bash
git status
```

There are 4 types of Git status:

1. Untracked → Git does not know about the files yet.
2. Modified → Changes were made in an already committed file.
3. Unmodified → No changes in file.
4. Staged → File is ready to be committed.

## Add and Commit

How Git tracks changed files:

- First add the file
- After adding, the file becomes staged
- Then commit the file

```bash
git add .
git commit -m "commit message"
```
