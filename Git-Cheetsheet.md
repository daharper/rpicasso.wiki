




# GIT Cheetsheet

Pull down from a specific branch (i.e. 22.08):

```bash
git clone -b 22.08 https://github.com/eque2/servicestream.git
```

If you want o pull a single branch:

```bash
git clone -b 22.08 --single-branch https://github.com/eque2/servicestream.git
```

Undo changes to a specific file:

```bash
git checkout -- file

git checkout -- db/schema.rb
```

Revert a change:

```bash
# get the commit hash from the git server (i.e. edba9ead59e4502acb40efaeb92cde30b0eb5c93)
git revert edba9ead59e4502acb40efaeb92cde30b0eb5c93
```

See the branches, and current branch:

```bash
git branch
```

Save changes and use later

```bash
# save changes and remove from current tree
git stash

# create a new branch and switch
git checkout <existing_branch>

# reload changes
git stash pop
```

Remove git from a project:

```bash
rm -rf .git
```
