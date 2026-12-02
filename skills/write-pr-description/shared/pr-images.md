# PR images

Before/after screenshots go in the PR description. They are never committed to the PR branch.

## Rules

- Do not add images to the PR branch. That means no `docs/pr-screenshots/`, no `docs/plans/<folder>/images/`, and no image files anywhere else in the diff. Existing committed images stay as they are. Do not add to them.
- Capture images into a scratch directory outside the repo, for example `$(mktemp -d)`. Name each file `<before|after>-<state>.png`, for example `before-noteTyped.png`.
- Host the images on a dedicated screenshot location in the repo, separate from the PR branch. The usual location is a long-lived branch named `pr-assets`: one folder per PR, images only. If the repo already keeps PR screenshots somewhere else, use that location instead of creating a second one.
- Link each image with a commit-pinned URL. A later commit on the screenshot branch must not change what an open PR shows.
- Never force-push, rewrite, or delete the screenshot branch. A pinned URL breaks if its commit is gone.
- If the push to that branch is rejected, stop and tell the user. Do not fall back to committing the images to the PR branch.

## Publish

`SLUG` is the PR's branch name, for example `desktop-sheets`. `SRC` is the scratch directory that holds the images. The script below uses a long-lived `pr-assets` branch. Create it only when the repo does not already have a screenshot location.

```bash
SLUG=desktop-sheets
SRC=/path/to/scratch/images
WT=$(mktemp -d)

if git ls-remote --exit-code --heads origin pr-assets >/dev/null 2>&1; then
  git fetch origin pr-assets
  git worktree add "$WT" -B pr-assets origin/pr-assets
else
  git worktree add --orphan -b pr-assets "$WT"
fi

mkdir -p "$WT/$SLUG" && cp "$SRC"/*.png "$WT/$SLUG/"
git -C "$WT" add "$SLUG"
git -C "$WT" commit -m "Add $SLUG screenshots"
git push origin pr-assets || { git -C "$WT" pull --rebase origin pr-assets && git push origin pr-assets; }

SHA=$(git -C "$WT" rev-parse HEAD)
git worktree remove "$WT"
echo "https://github.com/<owner>/<repo>/blob/$SHA/$SLUG/<file>.png?raw=true"
```

Use the full commit SHA from the last push. Every file you pushed is reachable at that SHA.

## When to publish

- Capture the before images before you edit any code, and publish them right away. A cloud session can be reclaimed before the PR opens, and local files are lost with it.
- Capture the after images when the change works, publish them, then write the PR description.

## In the PR description

Use a before/after table. One row per state. Size images with `<img width>` so the table stays readable: 400 for desktop shots, 95 to 200 for phone shots.

```markdown
| | before | after |
|---|---|---|
| Filled form | <img src="https://github.com/<owner>/<repo>/blob/<sha>/<slug>/before-noteTyped.png?raw=true" width="400"> | <img src="https://github.com/<owner>/<repo>/blob/<sha>/<slug>/after-noteTyped.png?raw=true" width="400"> |
```

Name the viewport above each table, for example `Desktop, 1440×900`. If a set of screens should look the same before and after, say so and show only the after column.
