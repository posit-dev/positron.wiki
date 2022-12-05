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

When you are done, you should see:

```
[~/work] ls -la
total 0
drwxr-xr-x   4 brian.lambert  staff   128 Dec  5 13:42 .
drwxr-x---+ 77 brian.lambert  staff  2464 Dec  5 13:44 ..
drwxr-xr-x  47 brian.lambert  staff  1504 Dec  5 13:10 positron
drwxr-xr-x  23 brian.lambert  staff   736 Dec  5 13:19 vscode-codicons
[~/work] 
```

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

### Step 5: Rebuild Codicons Distribution

From your vscode-codicons directory, run the `build` npm task:

```bash
npm run build
```

This will update the contents of the `vscode-codicons/dist` folder, which will need to be committed. Commit and push these changes to the vscode-codicon repository.

### Step 6: Update codicons.ttf Font File in Positron

From your vscode-codicons directory, run the `replace-in-positron` npm task:

```bash
npm run replace-in-positron
```

This will update the `src/vs/base/browser/ui/codicons/codicon/codicon.ttf` file in your positron folder.

Commit and push this change and you should be all set!