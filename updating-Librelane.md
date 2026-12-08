
Great\! You have LibreLane v3.0.x, and you also have a source-code checkout at:

bash

```bash
~/eda/librelane
```

That directory contains both `flake.nix` and `flake.lock`, so it is a Nix-based LibreLane installation.

The safest approach is to update the LibreLane source repository first, then rebuild or re-enter the Nix environment.

## 1. Check your current LibreLane Git version

Run:

bash

```bash
cd ~/eda/librelane

git status
git branch --show-current
git remote -v
git log -1 --oneline
```

This tells us whether you have local modifications and which Git branch and repository you are using.

## 2. Update the LibreLane repository

If `git status` shows a clean working tree, and you want the latest stable release, use:

bash

```bash
git switch main
git pull origin main
```

The `main` branch is LibreLane's stable branch. The `dev` branch is for newer development features.

LibreLane Documentation

If Git reports local changes, don't discard them. Back them up before switching branches.

## 3. Rebuild the Nix environment

After updating:

bash

```bash
nix-shell
```

Nix will resolve the updated dependencies and download cached binaries or build missing ones.

## 4. Verify the update

Inside the new Nix shell:

bash

```bash
librelane --version
librelane --smoke-test
```

The smoke test checks that LibreLane can run a basic design flow.

 
