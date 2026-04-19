Review the diff between master and the current branch for any issues before pushing.

Run `git diff master..HEAD` to get the diff and `git log master..HEAD --oneline` to see the commits.

Check for:
- Bugs or logic errors
- Security vulnerabilities (injection, hardcoded secrets, insecure defaults)
- Code quality issues (dead code, unclear naming, missing error handling at boundaries)
- Any breaking changes

Summarize your findings with:
1. **Critical** — must fix before pushing
2. **Warnings** — worth addressing but not blocking
3. **Looks good** — things done well
