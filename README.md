Here is the complete reference in one place, with the token section in its proper order. Your name, email and username are already filled in. Only change `PROJECT` (the repo name) and the file or branch names.

# Git and GitHub: Complete Reference

## 1. One-time setup (already done on your PC)

**Terminal:** use **Git Bash** on Windows (press the Windows key, type Git Bash). Type one command at a time and press Enter. To paste, use right-click → Paste or Shift + Insert.

```bash
git --version                                  # check Git is installed
git config --global user.name "Amrutha"
git config --global user.email "amrutha0146@gmail.com"
git config --global init.defaultBranch main
git config --global --list                     # check the settings saved
```

**Basic terminal commands:**

| Command | What it does |
|---|---|
| `pwd` | Shows which folder you are in |
| `ls` | Lists files in the current folder |
| `cd foldername` | Goes into a folder |
| `cd ..` | Goes back one folder |
| `cd ~` | Goes to your home folder |
| `cat file` | Prints a file's contents |

## 2. GitHub personal access token

**What it is:** a long random string that works like a password for Git. GitHub no longer accepts your account password for `push`, `pull` or `clone` over HTTPS, so Git needs a token.

**Create one:**
1. Log in at github.com → click your **profile picture** → **Settings**.
2. Scroll down the left menu → **Developer settings**.
3. **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
4. **Note:** any name, such as `college-laptop`. **Expiration:** for example 90 days. **Scopes:** tick **repo**.
5. Click **Generate token**.
6. **Copy the token now** (it starts with `ghp_`) and save it somewhere private. GitHub never shows it again.

**Use it:** when Git asks for credentials, the username is `amrutha146` and the password is the **token**. Nothing shows while you paste, which is normal. On Windows, a sign-in window may appear instead. Choose **Sign in with your browser**. You only need to do this once per computer, because Windows Credential Manager remembers it.

**If the token stops working** (expired, deleted, or an old login saved):
1. Generate a new token.
2. Press the Windows key, type **Credential Manager**, and open it.
3. Go to **Windows Credentials** and remove every entry starting with `git:https://github.com`.
4. Run `git push` again and sign in with the new token or the browser.

**Lost it or want to cancel it:** go to Settings → Developer settings → Personal access tokens, and click **Delete**. A lost token can't be recovered, so delete it and make a new one.

**Safety rules:**
- Never share your token or show it in screenshots.
- Never put it in code or commit it to a repo.
- Don't type it into the clone URL, because it gets saved in your Git config.
- On a shared or college computer, remove the saved login from Credential Manager when you finish.
- If someone may have seen it, delete it on GitHub immediately.

## 3. Start a NEW project and put it on GitHub

1. On GitHub: **+ → New repository**, name it `PROJECT`, choose **Public**, and **don't tick** "Add a README". Click **Create repository**.
2. In Git Bash:
```bash
cd ~
mkdir PROJECT
cd PROJECT
git init
echo "# PROJECT" > README.md
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/amrutha146/PROJECT.git
git push -u origin main
```
`git add .` stages everything in the folder. See Section 10 about `.gitignore` before using it on folders with data files.

## 4. Download an EXISTING repo (clone)

```bash
cd ~
git clone https://github.com/amrutha146/PROJECT.git
cd PROJECT
```
To use a different folder name, add it at the end: `git clone <url> myfolder`.

## 5. Daily workflow (what you'll use 90% of the time)

```bash
git pull                                    # 1. get the latest changes first
# ...edit your files...
git status                                  # 2. see what changed
git add file1.py file2.py                   # 3. stage files (or: git add .)
git commit -m "Describe what you changed"   # 4. save a snapshot
git push                                    # 5. upload to GitHub
```

**Useful checks:**
```bash
git status                  # what's changed or staged
git log --oneline           # history, one line per commit
git log --oneline --graph   # history with branch lines
git diff                    # exact changes not yet staged
git remote -v               # which GitHub URL you're linked to
```

## 6. Fetch vs pull

```bash
git fetch origin                        # download only, your files unchanged
git status                              # shows "behind by N commits"
git log --oneline main..origin/main     # see what's waiting
git pull origin main                    # download AND merge into your files
```
Fetch is "look" and pull is "look and bring it in".

## 7. Branches

```bash
git branch                       # list branches (* = current)
git checkout -b feature-name     # create and switch to a new branch
git checkout main                # switch back to main
git merge feature-name           # run on main: bring the branch in
git push origin feature-name     # upload the branch to GitHub
git branch -a                    # list local and remote branches
```
Newer Git also accepts `git switch main` and `git switch -c feature-name`.

## 8. Undoing things

| Situation | Command |
|---|---|
| Unstage a file (keep your edits) | `git restore --staged file.py` |
| Throw away edits to a file (not committed) | `git restore file.py` |
| Undo last commit, keep change **staged** | `git reset --soft HEAD~1` |
| Undo last commit, keep change **unstaged** | `git reset --mixed HEAD~1` |
| Undo last commit and **delete the change** | `git reset --hard HEAD~1` |
| Discard all uncommitted changes | `git reset --hard HEAD` |
| Undo a commit **already pushed** (safe) | `git revert <commit-id>` then `git push` |

`HEAD` means "where you are now" and `~1` means "one step back". `--hard` permanently deletes uncommitted work. Use `reset` only for commits you haven't pushed. For pushed commits, use `revert`, which makes a new commit that undoes the old one.

## 9. Deleting things

```bash
git branch -d feature-name               # delete local branch (only if merged)
git branch -D feature-name               # force delete, even if unmerged
git push origin --delete feature-name    # delete the branch on GitHub
git rm file.py                           # delete a file and stage the deletion
git commit -m "Delete file.py"
git push
```

## 10. Good habits

- Pull before you start working, and commit small and often with clear messages.
- Check `git status` before every commit.
- Never commit passwords, tokens or large data files. To ignore files, create a `.gitignore`:
```bash
echo "*.csv" >> .gitignore
echo "__pycache__/" >> .gitignore
echo ".ipynb_checkpoints/" >> .gitignore
```
- Don't run `git init` inside another repo's folder, and keep each project in its own folder. Your home folder has many loose files, so never run `git init` or `git add .` there.

## 11. Common problems and fixes

| Problem | Fix |
|---|---|
| **Authentication failed / 403** | You used your password, or the token expired or was deleted. Generate a new token and clear the old login in Credential Manager (Section 2). |
| **Lost my token** | It can't be recovered. Delete it on GitHub and generate a new one. |
| **Windows keeps using the wrong GitHub login** | Credential Manager → Windows Credentials → remove all `git:https://github.com` entries, then push again. |
| **Repository not found** | Wrong username or repo name, or the repo doesn't exist yet. Fix with `git remote set-url origin https://github.com/amrutha146/PROJECT.git`. |
| **Push rejected (non-fast-forward)** | GitHub has commits you don't. Run `git pull origin main`, then `git push`. |
| **"Author identity unknown"** | Redo the `git config --global` lines in Section 1. |
| **A weird text screen (Vim) opens** | Press **Esc**, type `:wq`, press Enter. |
| **"remote origin already exists"** | You're already linked. Check with `git remote -v`, or change it with `git remote set-url origin <url>`. |
| **"nothing to commit, working tree clean"** | You haven't changed anything since the last commit. Not an error. |
| **LF will be replaced by CRLF warning** | Harmless on Windows. Ignore it. |
| **Merge conflict** | Open the file, find the `<<<<<<<` and `>>>>>>>` markers, keep the correct text, delete the markers, then `git add file` and `git commit`. |
| **Not sure what's going on** | Run `git status`. It almost always tells you what to do next. |

## 12. The whole flow in one line

**edit → `git add` → `git commit` → `git push`**, and `git pull` whenever someone else (or another copy of you) may have pushed.

I can also put this into a Word or PDF file so you can print it or keep it offline.
