# Working on this site

## Branches
- Make all changes directly on the existing `testing` branch, and push them there.
- Do NOT create a new branch, even if the session suggests or assigns one (such as `claude/...`).
- After pushing to `testing`, stop and let the owner review.
- Only push to `main` (the live site) when the owner says to, e.g. "push to main". That covers only the changes they have just reviewed.

Start with:

    git fetch origin testing:refs/remotes/origin/testing
    git checkout testing || git checkout -b testing origin/testing
    git merge --ff-only origin/testing

## Notes
- Plain HTML, CSS and JavaScript with no build step. Preview from the repo root: `http-server . -p 8080`
- Don't use inline `style="..."` or inline scripts. Each page's Content-Security-Policy blocks them, so put styles in `styles.css`.
