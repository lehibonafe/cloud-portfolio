---
name: commit-push
description: Stage the current changes, write a Conventional Commits message from the diff, commit to the current branch and push it. Use this whenever the user asks to commit, push, "save my work to git", "commit and push", "push these changes" or similar in this repo, even if they don't name the skill. If the current branch is main, it stops and asks first, because pushing to main deploys the site to AWS.
---

# Commit and push

This repo is a static portfolio site. **Every push to `main` starts the GitHub Actions workflow in `.github/workflows/main.yml`, which syncs the site to S3 and invalidates CloudFront.** A push to `main` is a production deploy, so it needs the user's explicit go-ahead each time. A push to any other branch is safe and needs no extra confirmation.

The user asked for this skill so that committing is one step: look at what changed, write a good message, commit to the branch they're on, push.

## 1. Check the state of the repo

Run these together:

```bash
git status --short
git branch --show-current
git diff HEAD --stat
git log --oneline -10
```

- **Nothing to commit and nothing unpushed:** say so and stop.
- **Nothing to commit, but the branch is ahead of its remote:** skip to step 5 (push).
- **Detached HEAD** (empty branch name), or a merge/rebase in progress: stop and tell the user. Committing in that state is easy to lose or tangle.

## 2. Confirm before committing on main

If the current branch is `main`, ask the user with AskUserQuestion before staging anything. Say plainly that pushing will deploy the site to AWS, and give them these options:

- **Commit and push to main (deploys now)**
- **Create a branch instead**: create one named after the change, e.g. `fix/project-card-bg` or `feat/resume-link` (`git switch -c <name>`), and continue there. Uncommitted changes move with you.
- **Commit only, don't push**: commit to main locally and skip step 5.

Ask every time, even if they said yes earlier in the conversation. Each push deploys different content, so an earlier yes doesn't cover this one.

On any other branch, carry on without asking.

## 3. Stage the changes

Review the file list from `git status` before staging. Stage everything that belongs to the work (`git add -A`, or name the files), but leave out and mention:

- anything that looks like a secret: `.env*`, `*.pem`, `*.key`, `credentials*`, AWS keys in file contents, `.claude/settings.local.json`
- large or generated files that were clearly not meant to be committed (e.g. editor folders, OS junk such as `.DS_Store`)

If the user named specific files, stage only those.

## 4. Write the message and commit

Read the staged diff (`git diff --cached`) and write the message from what actually changed, not from file names alone.

Use **Conventional Commits**: `type(optional scope): summary`

- lowercase, imperative mood ("add", "fix", "align"), no trailing period, subject line at most about 72 characters
- describe what changed for the site, e.g. "align project-index with project-name", not "update style.css"

Types for this repo:

| Type | Use for |
|---|---|
| `feat` | a new page, section, project, link or feature |
| `fix` | something broken: layout bugs, dead links, wrong behaviour |
| `style` | visual or CSS tweaks that aren't fixing a bug (spacing, colours, fonts) |
| `refactor` | restructuring HTML/CSS/JS without a visible change |
| `docs` | README or other documentation |
| `ci` | `.github/workflows/` changes |
| `chore` | everything else: config, assets, housekeeping |

Scopes are optional. Use one when it adds clarity: `projects`, `404`, `cloudfront`, `theme`, `deploy`.

Examples:
- `style(projects): add white background to project cards`
- `fix: align project-index and project-name in a row`
- `ci: add pre-flight checks and rollback to deploy workflow`
- `feat(cloudfront): add clean URLs for project pages`

If the diff covers several unrelated changes, write the subject for the main one and add a short body with a bullet per change. If the changes are clearly separate pieces of work, offer to split them into separate commits instead.

If the user supplied a message, use it as given (tidy obvious typos only).

Commit with a heredoc so the message's formatting survives:

```bash
git commit -m "$(cat <<'EOF'
style(projects): add white background to project cards
EOF
)"
```

If a pre-commit hook fails, fix the problem it reports and make a new commit. Don't bypass hooks with `--no-verify`.

## 5. Push

```bash
git push -u origin HEAD
```

`-u` sets the upstream the first time a branch is pushed and does nothing harmful after that.

If the push is rejected because the remote has new commits, run `git pull --rebase`, then push again. If the rebase hits conflicts, stop and show the user the conflicting files. Never force-push: on `main` it can overwrite the live site's history.

## 6. Report

Tell the user in a few lines:

- the branch and the commit message
- that it was pushed (or why not)
- if it was `main`: that the deploy workflow is now running and they can watch it under the repo's Actions tab
- if it was another branch and no PR exists: that they can open a pull request to merge it into `main` when ready
- any files you deliberately left out, and why
