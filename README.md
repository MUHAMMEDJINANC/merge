# Git Merge Practice

![Git merge practice workflow](docs/cover.png)

A small version-control learning repository containing a simple text file and commit history. It serves as a place to practice tracking changes, branching, merging and resolving conflicts.

## Practice workflow

```bash
git clone https://github.com/MUHAMMEDJINANC/merge.git
cd merge
git switch -c practice/my-change
# Edit merge.txt and review your changes
git add merge.txt
git commit -m "Practice a change"
git switch main
git merge practice/my-change
```

These commands are an example for local practice. No application or production functionality is included.
