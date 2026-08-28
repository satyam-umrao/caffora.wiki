# 🤝 Git Workflow & Contribution Guidelines

This document defines the team collaboration standards, branch strategy, and commit etiquette for the Caffora repository.

---

## 🌳 Branching Strategy

| Branch | Purpose | Permissions & Deployment |
| :--- | :--- | :--- |
| **`main`** | **Production Branch** | Protected branch. Contains stable, production-ready code. Merged via Pull Requests (PRs). |
| **`work`** | **Development Branch** | Shared active collaboration branch for all feature additions and bug fixes. |
| `feat/*` / `fix/*` | **Feature / Bugfix Branches** | Optional dedicated branches branched off `work` for large multi-day features. |

---

## ☀️ Daily Development Cycle

```bash
# 1. Switch to work branch and pull remote changes
git switch work
git pull origin work

# 2. Check changed files
git status

# 3. Stage changes
git add .

# 4. Commit with descriptive semantic message
git commit -m "feat(reviews): add star breakdown and photo review support"

# 5. Push to remote work branch
git push origin work
```

---

## 🔀 Merging into Production (`main`)

Repository maintainers merge `work` into `main` after testing and validation:

```bash
git switch main
git pull origin main
git merge work
git push origin main
```

> **🛡️ Best Practice:** If branch protection is enabled on GitHub, open a **Pull Request (PR)** on GitHub from `work` → `main` and squash/merge after review.

---

## 🔄 Resolving Merge Conflicts

When merge conflicts occur during a pull or merge:

1. Identify conflicting files:
   ```bash
   git status
   ```
2. Open the files in your editor and choose the correct code blocks between `<<<<<<< HEAD` and `>>>>>>>`.
3. Stage the resolved files:
   ```bash
   git add .
   git commit -m "fix: resolve merge conflicts with work"
   git push origin work
   ```

---

## 📝 Commit Message Conventions

We follow conventional commit format: `<type>(<scope>): <short summary>`

- `feat`: A new user-facing feature (e.g. `feat(booking): add date-picker component`)
- `fix`: A bug fix (e.g. `fix(maps): prevent crash when coordinates are undefined`)
- `refactor`: Code changes that neither fix bugs nor add features
- `style`: Changes in formatting, Tailwind classes, or whitespace
- `docs`: Documentation updates (e.g. `docs(wiki): update Firestore schema`)
- `chore`: Maintenance tasks, dependency updates, or build configs

---

## 🔒 Security Best Practices

- ❌ **NEVER commit `.env` or `.env.local` files**.
- ❌ **NEVER commit Firebase Admin SDK JSON files** (`scripts/*.json`).
- ❌ **NEVER use `git push --force` on `main` or `work`**.
