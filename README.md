# Yo: a tiny Git in Go

Git stores your files under the hash of their content. That idea is so good that I wanted to build it once myself. **Yo** is the result: version control in one Go file.

```bash
go build -o yo .

yo init
yo add main.go
yo commit "first version"
yo log
```

## What is inside `.yo/`

| Path | Holds |
|---|---|
| `objects/` | Each file under its SHA-1 hash, and one object for each commit |
| `staging` | The list of files for the next commit |
| `logs/commits` | Hash, message and time |

Messages appear in a small [Bubble Tea](https://github.com/charmbracelet/bubbletea) screen. Press `q` to close it.

## What Git does and Yo does not

Commits have no parent, so there are no branches, no diff and no way back to an old version yet. `yo checkout` would be the best next step: the objects are already there.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
