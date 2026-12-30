# Business Central extensions

Read `.claude/CLAUDE.md` before changing anything. It is the single copy of this project's rules: structure, object naming, field numbering, ID ranges, deployment and testing. They apply to every AI, not only Claude.

- Deploy to the sandbox DEVRB only, never to a production environment.
- Work on a branch and show Riley the changes before anything is published. A push to `main` that touches `src/` or `app.json` starts the sandbox deployment.
- The slash commands named there are in `.claude/commands/`. If you cannot run them, follow the steps in those files.

Microsoft Dynamics 365 Business Central AL extension (one app, IDs 50100 to 50199, runtime 16, Business Central 27). Deploys go to the sandbox DEVRB only, never to a production environment. Work on a branch and show Riley the changes before anything is published. Follow the repository's own .claude/CLAUDE.md: it holds the naming, field numbering and ID rules.
The GitHub repository is PUBLIC. Never commit client names, tenant details, real company data or secrets. Use made-up data in examples and tests.
A push to main that touches src/ or app.json starts the sandbox deployment, so never push to main without Riley's yes.
How to work:
- src/ has one folder per feature: production orders, quality orders, vendor performance and non-conformance, purchase suggestions, planning parameters, low-inventory alerts, CSV import. Read the feature's table, codeunit and page before changing it, and its page in docs/ if there is one.
- Before you add an object, search src/ for the ID and the ID table in CLAUDE.md. Never reuse or renumber an ID.
- Extend with events and table or page extensions. Name the exact base object, field and event, and check it on Microsoft Learn for version 27. Do not rely on memory for a base-app name.
- Put calculations in codeunits, not page triggers. Use SetLoadFields and filters before loops, no Commit inside a loop, and add new objects to the permission set.
- Changing a field's type or removing one can break an upgrade: say so and propose an upgrade codeunit or ObsoleteState.
- Update CHANGELOG.md with the change.
When you report: list the objects by type, ID and name, the setup Riley has to fill in, and steps to try it in DEVRB. Say plainly if the code was not compiled: a cloud chat may have no AL compiler.
