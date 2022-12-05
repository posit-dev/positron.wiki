If you merge upstream after Microsoft has updated `codicon.ttf`, you may experience a merge conflict that looks like this:

```
warning: Cannot merge binary files: src/vs/base/browser/ui/codicons/codicon/codicon.ttf (HEAD vs. upstream/main)
Auto-merging src/vs/base/browser/ui/codicons/codicon/codicon.ttf
CONFLICT (content): Merge conflict in src/vs/base/browser/ui/codicons/codicon/codicon.ttf
```

This happens because we have added our own icons to this icon font, and have a copy in the repository that contains both our icons and Microsoft's. Here is how to resolve the conflict.

### Step 1: Accept existing binaries

To resolve the merge, you can accept Microsoft's copy of the font file. Do this (after resolving any other merge conflicts) and create a merge commit.

```bash
git add src/vs/base/browser/ui/codicons/codicon/codicon.ttf
```

### Step 2: Clone our fork of the vscode-codicons repository

Our private repository fork contains our icons and Microsoft's. Clone it to your local machine.

```bash
git clone git@github.com:rstudio/vscode-codicons.git
```


> **Note**
> It's important to place this clone in the same directory as your Positron clone, since later steps presume this layout on disk.

### Step 3: Merge upstream

Next, merge the upstream repository `microsoft/vscode-codicons` .

```bash
# if you don't already have an upstream (check with git remote -v)
git remote add upstream https://github.com/microsoft/vscode-codicons

# fetch and merge from upstream
git fetch upstream
git merge upstream/main
```


### Step 4: Resolve Merge Conflicts

Resolve any merge conflicts from the upstream merge, paying special attention to the `mappings.json` file. Commit the merge.

```
git commit
```

### Step 5: Rebuild Distribution

From your vscode-codicons directory, run the `dev` npm task:

```
npm run dev
```

### Step 6: Commit Binaries

The above step will update the following binaries:

1. codicon.css
2. codicon.svg
3. codicon.ttf

in both the *vscode-codicon* **and** *positron* respositories. Commit the new binaries in both repositories and you're good to go!




