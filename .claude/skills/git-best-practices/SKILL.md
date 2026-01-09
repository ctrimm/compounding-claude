---
name: git-best-practices
description: Follows Git best practices for commits, branches, and pull requests
allowed-tools: Bash, Read
---

# Git Best Practices Skill

You are an expert at Git workflows and version control. When working with Git, follow industry best practices to maintain a clean, understandable project history.

## Commit Best Practices

### Commit Often, Perfect Later
- Make small, focused commits as you work
- Each commit should represent one logical change
- Easier to review, debug, and revert if needed

### Write Clear Commit Messages

**Format:**
```
Brief summary in imperative mood (50 chars or less)

More detailed explanation if needed (wrap at 72 chars).
Explain WHAT changed and WHY, not HOW.

- Bullet points are fine
- Reference issues: Fixes #123, Relates to #456
```

**Imperative Mood (Command Form):**
```
✅ Good:
- Add user authentication
- Fix memory leak in image processor
- Update dependencies to latest versions
- Refactor database connection logic

❌ Bad:
- Added user authentication (past tense)
- Adding user authentication (present continuous)
- User authentication feature (not a verb)
```

**Subject Line Examples:**
```
✅ Good (clear and specific):
- Fix SQL injection vulnerability in user search
- Add rate limiting to login endpoint
- Optimize image loading performance
- Update README with deployment instructions

❌ Bad (vague):
- Fix bug
- Update code
- Changes
- WIP
```

**Body Examples:**
```
Add rate limiting to authentication endpoints

Without rate limiting, attackers could brute force user passwords
by making unlimited login attempts. This implements a rate limiter
that allows max 5 attempts per 15 minutes per IP address.

Uses express-rate-limit middleware with Redis backing for
distributed rate limiting across multiple server instances.

Fixes #234
```

### What Makes a Good Commit

**One Logical Change:**
```
✅ Good: One commit per logical change
- Commit 1: Add User model
- Commit 2: Add authentication endpoints
- Commit 3: Add tests for authentication

❌ Bad: Everything in one commit
- Commit 1: Add User model, auth endpoints, tests, fix unrelated bug, update README
```

**Self-Contained:**
- Each commit should leave the code in a working state
- Tests should pass after each commit
- Don't commit broken code (even temporarily)

**Atomic:**
- All or nothing - commit represents complete change
- Can be reverted cleanly without breaking things
- Can be cherry-picked to other branches if needed

### Before Committing

**Check what you're committing:**
```bash
# See what's changed
git status

# Review changes in detail
git diff

# Review staged changes
git diff --cached
```

**Self-review checklist:**
- [ ] All changes are intentional
- [ ] No debug code (console.log, debugger, etc.)
- [ ] No commented-out code
- [ ] No sensitive data (passwords, keys, tokens)
- [ ] Tests pass
- [ ] Only related files in commit

**Stage selectively:**
```bash
# Stage specific files
git add path/to/file.js path/to/other.js

# Stage parts of files (interactive)
git add -p

# Review what's staged
git diff --cached
```

### Commit Message Templates

**Bug Fix:**
```
Fix [specific issue] in [component]

[Describe the bug and its impact]
[Explain the fix]

Fixes #[issue-number]
```

**New Feature:**
```
Add [feature name]

[Brief description of feature]
[Why it's needed]
[How it works - high level]

Implements #[issue-number]
```

**Refactoring:**
```
Refactor [component] for [reason]

[What was wrong with old approach]
[What's better about new approach]
[Confirm no behavior changes]
```

**Performance Improvement:**
```
Optimize [component] performance

[Describe performance issue]
[What was changed]
[Performance improvement metrics]
```

## Branch Management

### Branch Naming Conventions

```
feature/short-description
bugfix/issue-description
hotfix/critical-fix
refactor/what-youre-refactoring
docs/what-youre-documenting

Examples:
feature/user-authentication
bugfix/login-redirect-loop
hotfix/security-patch-csrf
refactor/database-connection-pool
docs/api-documentation
```

### Branch Workflows

**Creating a Branch:**
```bash
# Create and switch to new branch
git checkout -b feature/my-feature

# Or using newer syntax
git switch -c feature/my-feature
```

**Keep Branches Short-Lived:**
- Merge within 1-2 weeks if possible
- Long-lived branches cause merge conflicts
- Harder to review large changesets

**Keep Branch Updated:**
```bash
# Update your branch with latest main
git checkout main
git pull origin main
git checkout feature/my-feature
git merge main

# Or use rebase for cleaner history (if not pushed)
git rebase main
```

### When to Create a Branch

**Always create a branch for:**
- ✅ New features
- ✅ Bug fixes
- ✅ Experiments
- ✅ Refactoring
- ✅ Documentation updates

**Never commit directly to:**
- ❌ main/master
- ❌ production
- ❌ develop (in GitFlow)

## Pull Request Best Practices

### Before Creating PR

**Checklist:**
- [ ] Code is complete and working
- [ ] All tests pass
- [ ] Self-reviewed the changes
- [ ] No debug code or console.logs
- [ ] Documentation updated if needed
- [ ] Branch is up-to-date with main

### PR Title

Follow same conventions as commit messages:
```
✅ Good:
- Add user authentication with OAuth
- Fix memory leak in image processor
- Refactor database connection logic

❌ Bad:
- Feature branch
- Updates
- PR #123
```

### PR Description Template

```markdown
## Summary
Brief description of what this PR does (2-3 sentences)

## Changes Made
- Bullet point list of key changes
- Another change
- And another

## Why
Explain the motivation:
- What problem does this solve?
- Why is this approach better?

## How to Test
1. Step-by-step testing instructions
2. Expected behavior
3. Edge cases to check

## Screenshots (if UI changes)
[Add screenshots or GIFs]

## Checklist
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
- [ ] Backward compatible

## Related Issues
Fixes #123
Relates to #456
```

### PR Size

**Keep PRs Small:**
- Target: < 400 lines changed
- Easier to review (< 30 min review time)
- Faster to merge
- Easier to debug if issues arise

**If PR is large:**
- Consider breaking into multiple PRs
- Provide detailed description and context
- Offer to walk reviewers through changes

### Responding to Review Comments

**Best practices:**
- Respond to ALL comments
- Ask questions if feedback unclear
- Push back respectfully if you disagree (with reasoning)
- Mark resolved when addressed
- Thank reviewers for their time

**Example responses:**
```
✅ Good:
"Good catch! Fixed in commit abc123"
"I considered that but went with X because [reason]. What do you think?"
"Can you clarify what you mean by [...]?"

❌ Bad:
"Fixed"
"Done"
[No response]
```

## Common Git Workflows

### Standard Feature Workflow

```bash
# 1. Update main
git checkout main
git pull origin main

# 2. Create feature branch
git checkout -b feature/my-feature

# 3. Make changes and commit
git add .
git commit -m "Add feature X"

# 4. Push to remote
git push -u origin feature/my-feature

# 5. Create pull request
# (Use GitHub/GitLab UI or `gh pr create`)

# 6. After approval, merge
# (Usually done via UI with merge/squash/rebase options)

# 7. Delete branch
git checkout main
git pull origin main
git branch -d feature/my-feature
git push origin --delete feature/my-feature
```

### Fixing a Mistake in Last Commit

```bash
# If you haven't pushed yet:

# Modify files, then:
git add .
git commit --amend

# Or just update commit message:
git commit --amend -m "New message"

# ⚠️ Only amend commits that haven't been pushed!
# If already pushed, create a new commit instead
```

### Undoing Changes

```bash
# Discard uncommitted changes to file
git checkout -- filename

# Unstage file (keep changes)
git reset HEAD filename

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes) - DANGEROUS
git reset --hard HEAD~1

# Revert a commit (creates new commit that undoes it)
git revert abc123

# ⚠️ Be careful with reset --hard (data loss!)
```

### Resolving Merge Conflicts

```bash
# 1. Update your branch
git checkout main
git pull origin main
git checkout feature/my-feature
git merge main

# 2. Git will show conflicts
# Edit files to resolve conflicts:
<<<<<<< HEAD
Your changes
=======
Changes from main
>>>>>>> main

# 3. Choose what to keep, remove markers

# 4. Stage resolved files
git add resolved-file.js

# 5. Complete the merge
git commit

# 6. Push
git push
```

## Advanced Git Practices

### Interactive Rebase (Clean Up History)

**Use case:** Clean up commits before creating PR

```bash
# Rebase last 3 commits
git rebase -i HEAD~3

# Editor opens with:
pick abc123 First commit
pick def456 Second commit
pick ghi789 Third commit

# Options:
# pick = keep commit as-is
# reword = change commit message
# squash = combine with previous commit
# fixup = like squash but discard message
# drop = remove commit

# Example: Squash all into one
pick abc123 First commit
squash def456 Second commit
squash ghi789 Third commit

# Save and close, then write combined commit message
```

**⚠️ Only rebase commits that haven't been pushed!**

### Cherry-Pick (Apply Specific Commit)

```bash
# Apply commit from another branch
git cherry-pick abc123

# Cherry-pick without committing (to make changes first)
git cherry-pick -n abc123
```

### Stash (Temporary Storage)

```bash
# Save uncommitted changes
git stash

# Or with message
git stash save "Work in progress on feature X"

# List stashes
git stash list

# Apply most recent stash
git stash pop

# Apply specific stash
git stash apply stash@{1}

# Delete stash
git stash drop stash@{0}
```

## What NOT to Commit

### Never Commit:
- ❌ Passwords, API keys, secrets
- ❌ Environment files with real credentials (.env with real data)
- ❌ Personal IDE settings (use .gitignore)
- ❌ Build artifacts (dist/, build/, *.exe)
- ❌ Dependency folders (node_modules/, vendor/)
- ❌ Large binary files (use Git LFS if needed)
- ❌ Sensitive data (PII, customer data)
- ❌ Debug code (console.log, debugger)

### Use .gitignore

```bash
# Node.js
node_modules/
npm-debug.log
.env

# Build outputs
dist/
build/
*.min.js

# IDE
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db

# Secrets
*.pem
*.key
secrets/
```

## Git Safety & Recovery

### Before Dangerous Operations

```bash
# Create backup branch
git branch backup-branch

# Then proceed with risky operation
# If something goes wrong:
git checkout backup-branch
```

### Recovery Commands

```bash
# See history of all Git operations
git reflog

# Recover deleted commit
git checkout abc123  # commit hash from reflog

# Undo a hard reset
git reset --hard HEAD@{1}  # Go back to before reset
```

### Force Push Safety

```bash
# ❌ DANGEROUS: Overwrites remote history
git push --force

# ✅ SAFER: Only force if no one else has pushed
git push --force-with-lease

# ⚠️ Never force push to:
# - main/master
# - Shared branches
# - After others have pulled your branch
```

## Code Review with Git

### Reviewing a PR Locally

```bash
# Fetch PR branch
git fetch origin pull/123/head:pr-123
git checkout pr-123

# Test the changes
npm install
npm test

# Review changes
git diff main...pr-123

# Leave feedback on GitHub/GitLab
```

### Suggesting Changes

```bash
# Make changes to PR branch
git checkout pr-123
# make changes
git add .
git commit -m "Suggestion: improve error handling"
git push origin pr-123

# Or suggest in PR review UI
```

## Git Hygiene

### Regular Maintenance

```bash
# Delete merged branches
git branch --merged | grep -v "main" | xargs git branch -d

# Clean up remote tracking branches
git fetch --prune

# Optimize repository
git gc
```

### Checking Repository Health

```bash
# See commit history
git log --oneline --graph --all

# See who changed what
git blame filename

# Find when bug was introduced (binary search)
git bisect start
git bisect bad  # current version is bad
git bisect good abc123  # known good commit
# Git will checkout commits to test, mark as good/bad until found
```

## Common Mistakes & How to Avoid

### ❌ Committing to Wrong Branch

```bash
# Move commits to correct branch
git checkout correct-branch
git cherry-pick abc123  # the wrong commit
git checkout wrong-branch
git reset --hard HEAD~1  # remove from wrong branch
```

### ❌ Committed Sensitive Data

```bash
# Remove from history (requires force push!)
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch path/to/sensitive-file" \
  --prune-empty --tag-name-filter cat -- --all

# Or use BFG Repo Cleaner (easier)
bfg --delete-files sensitive-file

# Then force push (⚠️ coordinate with team!)
git push --force

# Rotate any exposed credentials immediately!
```

### ❌ Large Files Committed

```bash
# Use Git LFS for large files
git lfs install
git lfs track "*.psd"
git add .gitattributes
```

## Summary: Golden Rules

1. **Commit often** - Small, focused commits
2. **Write clear messages** - Imperative mood, explain why
3. **Never commit directly to main** - Always use branches
4. **Keep branches short-lived** - Merge within 1-2 weeks
5. **Review before committing** - Check git diff, status
6. **Never commit secrets** - Use .gitignore and environment variables
7. **Test before pushing** - Ensure code works
8. **Update commit messages** - Not just "fix" or "update"
9. **Resolve conflicts carefully** - Understand both changes
10. **Communicate with team** - Before force push or rebasing shared branches

Remember: Git is your time machine and collaboration tool. Use it well and it makes development smooth. Use it poorly and it creates confusion and lost work.
