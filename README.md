# git-try

Cheap, instant git sandboxes using APFS copy-on-write clones.

Like `git worktree`, but faster. Creation is instant and costs zero disk space until files diverge.

## Why

Git worktrees require checking out every file. On large repos, that takes time and disk space.

`git-try` uses APFS clonefile() instead—the new directory appears instantly and shares all unchanged blocks with the original.

## Install

```bash
curl -o ~/bin/git-try https://raw.githubusercontent.com/USER/git-try/main/git-try
chmod +x ~/bin/git-try
```

Requires `~/bin` in your `PATH`. macOS only (APFS).

## Usage

```bash
git try add feature-x              # sandbox on current branch
git try add feature-x main         # sandbox on main branch
git try add feature-x origin/main  # sandbox from origin/main
git try add -f clean origin/main   # force: discard uncommitted changes

cd $(git try path feature-x)       # enter sandbox
# ... work with normal git commands ...

git try list                       # list sandboxes
git try remove feature-x           # clean up
```

## Commands

| Command                    | Description        |
| -------------------------- | ------------------ |
| `add [-f] [name] [branch]` | Create sandbox     |
| `list`                     | List sandboxes     |
| `remove <name>`            | Remove sandbox     |
| `path <name>`              | Print sandbox path |

## How It Works

```
~/project/              # your repo
~/project-try/          # sandbox container (created automatically)
  ├── feature-x/        # sandbox 1
  ├── feature-y/        # sandbox 2
  └── .git-try-base     # tracks base repo location
```

Each sandbox is a full repo clone. Use normal git commands inside—rebase, merge, cherry-pick, push.

## Use Cases

- **Parallel work**: Multiple branches checked out simultaneously
- **Experiments**: Try something without affecting your working tree
- **Code review**: Check out a PR while keeping your current work
- **CI/tooling**: Cheap isolated environments for scripts

## Comparison to Worktrees

|                | `git worktree`     | `git-try`                 |
| -------------- | ------------------ | ------------------------- |
| Creation time  | Checkout all files | Instant                   |
| Disk usage     | Full working tree  | Zero (until files change) |
| Shares `.git`  | Yes                | No (full clone)           |
| Branch locking | Yes                | No                        |

## Requirements

- macOS with APFS filesystem
- Bash
- Git

## License

MIT
