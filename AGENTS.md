## Versionierung

Bei jeder Änderung die Projektversion im selben Pull Request um einen Schritt erhöhen. Das Versionsschema des Projekts beibehalten und zugehörige Manifeste, Lockdateien und Versionsanzeigen synchron halten.

## Working rules (public repository)

- Maintainers define the goal and approve a concrete plan before multi-step or major changes
  (scope, files, tests, rollback); small reversible fixes may proceed. Ground every change in
  the live repo and docs; evidence before claims; report checks actually run and limits honestly.
- One complete change set at a time: implement -> verify with the project's documented
  checks/tests -> fix -> record evidence -> commit. Keep the existing version-bump rule above in
  the same pull request.
- Automatic closeout: run the documented lint/tests/CI checks before committing or handing off
  and fix failures; do not leave checks for maintainers to run manually.
- Git: keep branches clean; stage explicit paths; never commit secrets, credentials, local
  paths, cookies, download history, or private data; never force-push or rewrite history. Do not
  create/merge pull requests or make releases without maintainer approval.
- GitHub Issues + Project "mediafetch Development" (private) is the workflow tracker: follow
  Focus (one Now, max 3 Next), document new work in issues using `.github/ISSUE_TEMPLATE/`, and
  close only with evidence. Keep this repository's work separate from other repositories.
- Privacy: public repository files, branches, issues and pull requests must contain only
  technical project information; keep personal notes, environment details and private KB
  content out.
