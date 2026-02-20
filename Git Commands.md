# 🚀 Git Commands Quick Reference

---

## 🔹 Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## 🔹 Initialize Repository

```bash
git init
```

---

## 🔹 Check Status

```bash
git status
```

---

## 🔹 Add Files

```bash
git add filename        # Add specific file
git add .               # Add all files
```

---

## 🔹 Commit

```bash
git commit -m "Your commit message"
```

---

## 🔹 View Logs

```bash
git log
git log --oneline
git log -3              # Last 3 commits
```

---

## 🔹 Branch Commands

```bash
git branch                  # Show branches
git branch branch_name      # Create branch
git checkout branch_name    # Switch branch
git switch branch_name      # Modern switch command
git checkout -b new_branch  # Create and switch
```

---

## 🔹 Checkout Specific Commit

```bash
git checkout commit_hash
```

Return to latest branch:

```bash
git checkout main
```

---

## 🔹 Reset (⚠️ Use Carefully)

```bash
git reset --soft HEAD~1   # Undo commit, keep changes staged
git reset --hard HEAD~1   # Undo commit, delete changes
```

---

## 🔹 Connect to GitHub

```bash
git remote add origin https://github.com/username/repository.git
git push -u origin main
```

---

## 🔹 Pull Latest Changes

```bash
git pull origin main
```

---

## 🔹 Push Changes

```bash
git push
```

---

## 🔹 See Differences

```bash
git diff
git diff --staged
```

---

# 📌 Common File Status Indicators (VS Code)

- `U` → Untracked  
- `M` → Modified  
- `A` → Added (staged)  
- `D` → Deleted  
- `R` → Renamed  

---

✨ Tip: Run `git status` often to understand what's happening.
