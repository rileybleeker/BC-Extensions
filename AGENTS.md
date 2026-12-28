# Business Central extensions

Read `.claude/CLAUDE.md` before changing anything. It is the single copy of this project's rules: structure, object naming, field numbering, ID ranges, deployment and testing. They apply to every AI, not only Claude.

- Deploy to the sandbox DEVRB only, never to a production environment.
- Work on a branch and show Riley the changes before anything is published. A push to `main` that touches `src/` or `app.json` starts the sandbox deployment.
- The slash commands named there are in `.claude/commands/`. If you cannot run them, follow the steps in those files.
