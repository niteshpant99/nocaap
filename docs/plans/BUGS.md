# BUGS AND ISSUES TO FIX

## Pull request being created for each folder

**STATUS:** IDENTIFIED

**ISSUE:**
Instead of creating a pull request for each folder, we should create a single pull request for all the folders. 
Before creating the pull request, we should do a git diff check and ONLY create the pull request if there are changes.
If a folder has no changes, we should not create a pull request for it.

### Example 

In this example, I selected all packages for pushing. Only colors package has changes. So only the colors package should have a pull request created.

```zsh
nocaap -h
Usage: nocaap [options] [command]

Normalized Organizational Context-as-a-Package

Standardize your AI agent context across teams.
Run `nocaap setup` to get started.

Options:
  -V, --version                   output the version number
  -h, --help                      display help for command

Commands:
  setup [options]                 Interactive setup wizard to configure context packages
  add [options] <repo>            Add a context package from a Git repository
  update [options] [alias]        Update context packages and regenerate index
  list|ls                         List installed context packages
  remove|rm [options] <alias>     Remove a context package
  config [options] [key] [value]  Manage nocaap configuration
  push [options] [alias]          Push local changes to upstream as a PR
  index [options]                 Build INDEX.md and search index for AI agent access
  serve [options]                 Start the MCP server for AI agent access
  help [command]                  display help for command
MacBook-Pro-2:work niteshpant$ nocaap -V
0.0.2
MacBook-Pro-2:work niteshpant$ nocaap update

Updating context packages

ℹ Updating 15 package(s)...

ℹ identity-identity: Already up-to-date
⚠ identity-colors: Has uncommitted changes
ℹ strategy-strategy: Already up-to-date
ℹ capabilities-capabilities: Already up-to-date
ℹ capabilities-services: Already up-to-date
ℹ portfolio-portfolio: Already up-to-date
ℹ portfolio-past-projects: Already up-to-date
ℹ portfolio-projects: Already up-to-date
ℹ labs-pocs: Already up-to-date
ℹ labs-2025-q1: Already up-to-date
ℹ labs-2025-q2: Already up-to-date
ℹ labs-products: Already up-to-date
ℹ labs-research: Already up-to-date
ℹ standards-delivery: Already up-to-date
ℹ standards-engineering: Already up-to-date

──────────────────────────────────────────────────

ℹ 14 package(s) already up-to-date
⚠ 1 package(s) skipped
  identity-colors: Uncommitted changes (commit or discard first)
MacBook-Pro-2:work niteshpant$ nocaap push

nocaap Push


ℹ Select packages to push:

? Select packages to push: identity-identity (git@github.com:DevDashProducts/context-hub.git), identity-colors (git@github.com:DevDashProducts/context-hub.git), strategy-strategy 
(git@github.com:DevDashProducts/context-hub.git), capabilities-capabilities (git@github.com:DevDashProducts/context-hub.git), capabilities-services (git@github.com:DevDashProducts/context-hub.git), 
portfolio-portfolio (git@github.com:DevDashProducts/context-hub.git), portfolio-past-projects (git@github.com:DevDashProducts/context-hub.git), portfolio-projects 
(git@github.com:DevDashProducts/context-hub.git), labs-pocs (git@github.com:DevDashProducts/context-hub.git), labs-2025-q1 (git@github.com:DevDashProducts/context-hub.git), labs-2025-q2 
(git@github.com:DevDashProducts/context-hub.git), labs-products (git@github.com:DevDashProducts/context-hub.git), labs-research (git@github.com:DevDashProducts/context-hub.git), standards-delivery 
(git@github.com:DevDashProducts/context-hub.git), standards-engineering (git@github.com:DevDashProducts/context-hub.git)

──────────────────────────────────────────────────

ℹ Pushing identity-identity...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /identity

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/identity-identity-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for identity-identity:
ℹ   https://github.com/DevDashProducts/context-hub/pull/5
──────────────────────────────────────────────────

ℹ Pushing identity-colors...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /identity/colors

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/identity-colors-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for identity-colors:
ℹ   https://github.com/DevDashProducts/context-hub/pull/6
──────────────────────────────────────────────────

ℹ Pushing strategy-strategy...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /strategy

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/strategy-strategy-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for strategy-strategy:
ℹ   https://github.com/DevDashProducts/context-hub/pull/7
──────────────────────────────────────────────────

ℹ Pushing capabilities-capabilities...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /capabilities

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/capabilities-capabilities-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for capabilities-capabilities:
ℹ   https://github.com/DevDashProducts/context-hub/pull/8
──────────────────────────────────────────────────

ℹ Pushing capabilities-services...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /capabilities/services

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/capabilities-services-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for capabilities-services:
ℹ   https://github.com/DevDashProducts/context-hub/pull/9
──────────────────────────────────────────────────

ℹ Pushing portfolio-portfolio...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /portfolio

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/portfolio-portfolio-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for portfolio-portfolio:
ℹ   https://github.com/DevDashProducts/context-hub/pull/10
──────────────────────────────────────────────────

ℹ Pushing portfolio-past-projects...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /portfolio/past-projects

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/portfolio-past-projects-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for portfolio-past-projects:
ℹ   https://github.com/DevDashProducts/context-hub/pull/11
──────────────────────────────────────────────────

ℹ Pushing portfolio-projects...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /portfolio/projects

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/portfolio-projects-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for portfolio-projects:
ℹ   https://github.com/DevDashProducts/context-hub/pull/12
──────────────────────────────────────────────────

ℹ Pushing labs-pocs...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /labs/pocs

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/labs-pocs-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for labs-pocs:
ℹ   https://github.com/DevDashProducts/context-hub/pull/13
──────────────────────────────────────────────────

ℹ Pushing labs-2025-q1...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /labs/pocs/2025-q1

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/labs-2025-q1-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for labs-2025-q1:
ℹ   https://github.com/DevDashProducts/context-hub/pull/14
──────────────────────────────────────────────────

ℹ Pushing labs-2025-q2...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /labs/pocs/2025-q2

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/labs-2025-q2-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for labs-2025-q2:
ℹ   https://github.com/DevDashProducts/context-hub/pull/15
──────────────────────────────────────────────────

ℹ Pushing labs-products...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /labs/products

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/labs-products-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for labs-products:
ℹ   https://github.com/DevDashProducts/context-hub/pull/16
──────────────────────────────────────────────────

ℹ Pushing labs-research...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /labs/research

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/labs-research-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for labs-research:
ℹ   https://github.com/DevDashProducts/context-hub/pull/17
──────────────────────────────────────────────────

ℹ Pushing standards-delivery...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /standards/delivery

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/standards-delivery-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for standards-delivery:
ℹ   https://github.com/DevDashProducts/context-hub/pull/18
──────────────────────────────────────────────────

ℹ Pushing standards-engineering...
  Source: git@github.com:DevDashProducts/context-hub.git
  Path: /standards/engineering

✔ Upstream in sync
✔ Cloned to temp directory
✔ Created branch: nocaap/standards-engineering-20260217
✔ Changes copied
✔ Changes committed
✔ Pushed to remote
✔ PR created

✔ PR created for standards-engineering:
ℹ   https://github.com/DevDashProducts/context-hub/pull/19

──────────────────────────────────────────────────

✔ 15 package(s) pushed successfully.

ℹ Pull Requests:
  identity-identity: https://github.com/DevDashProducts/context-hub/pull/5
  identity-colors: https://github.com/DevDashProducts/context-hub/pull/6
  strategy-strategy: https://github.com/DevDashProducts/context-hub/pull/7
  capabilities-capabilities: https://github.com/DevDashProducts/context-hub/pull/8
  capabilities-services: https://github.com/DevDashProducts/context-hub/pull/9
  portfolio-portfolio: https://github.com/DevDashProducts/context-hub/pull/10
  portfolio-past-projects: https://github.com/DevDashProducts/context-hub/pull/11
  portfolio-projects: https://github.com/DevDashProducts/context-hub/pull/12
  labs-pocs: https://github.com/DevDashProducts/context-hub/pull/13
  labs-2025-q1: https://github.com/DevDashProducts/context-hub/pull/14
  labs-2025-q2: https://github.com/DevDashProducts/context-hub/pull/15
  labs-products: https://github.com/DevDashProducts/context-hub/pull/16
  labs-research: https://github.com/DevDashProducts/context-hub/pull/17
  standards-delivery: https://github.com/DevDashProducts/context-hub/pull/18
  standards-engineering: https://github.com/DevDashProducts/context-hub/pull/19

```

**SOLUTION:**


## nocaap push creates a path mismatch in root repo

**STATUS:** IDENTIFIED

**ISSUE:**
When I do `nocaap push` for a package, it creates a NEW path in the root repo. 

This is a **path duplication bug** in `nocaap push` for nested package paths.

- In `docs/images/context-hub-color-folder.png`, the real repo location is `identity/colors/...`.
- In `docs/images/color-pr-error.png`, the PR writes to `identity/colors/identity/colors/...` (path repeated).
- In `docs/images/pr-working-correctly.png`, a non-nested path (`identity`) lands correctly (`identity/team.md`), which confirms this is specific to nested paths.


### Example
See @docs/images 

The screenshots show a path mismatch (`identity/colors` expected vs `identity/colors/identity/colors` in PR).

**SOLUTION:**

**Proposed exact bug name:**
- **Nested Sparse Path Double-Prefix Bug**
- (short label: **Push Path Duplication Bug**)
- slug style: `push-nested-path-duplication`

This name captures the exact behavior: during `push`, the sparse path gets effectively applied twice, creating a new incorrect subtree instead of updating the existing one.


```ts:src/commands/push.ts:184:197
const targetPath = pkg.path
  ? paths.join(tempDir, pkg.path.replace(/^\/+/, ''))
  : tempDir;

// Copy all files from package to target (excluding .git)
const items = await fs.readdir(packagePath);
for (const item of items) {
  if (item === '.git') continue;
  const srcPath = paths.join(packagePath, item);
  const destPath = paths.join(targetPath, item);
  await fs.copy(srcPath, destPath, { overwrite: true });
}
```

Separate from this (also in your bug notes) is the other issue: PRs are being created for unchanged packages.

## Runtime dependency vulnerabilities from npm audit

**STATUS:** IDENTIFIED (PRIORITY: HIGH)

**ISSUE:**
`npm audit --omit=dev` reports runtime vulnerabilities:
- 1 critical
- 3 high
- 1 moderate
- 5 low

Most important risks:
- `simple-git` (critical): GHSA-r275-fr43-pm7q
- `@modelcontextprotocol/sdk` (high): GHSA-345p-7cg4-v4c7
- `@hono/node-server` + `hono` (high): multiple advisories
- `tmp` chain via `@inquirer/prompts` (requires breaking upgrade path if forced)

This is separate from CI lockfile sync issues, but both should be addressed before/with next release cut.

### Evidence
Current direct/runtime dependencies include:
- `@modelcontextprotocol/sdk` and `simple-git` in `package.json`
- locked versions currently include:
  - `@modelcontextprotocol/sdk` 1.25.2
  - `simple-git` 3.30.0
  - `@hono/node-server` 1.19.9
  - `hono` 4.11.4

**SOLUTION:**
1. Create a dedicated security hardening branch from `develop`.
2. Upgrade direct deps first (prefer latest safe):
   - `simple-git`
   - `@modelcontextprotocol/sdk`
   - `@inquirer/prompts` (evaluate breaking changes carefully)
3. Run `npm audit fix` for non-breaking updates.
4. Avoid blind `npm audit fix --force`; use only after reviewing breaking impact.
5. Re-run full gates:
   - `npm ci`
   - `npm run check`
   - `npm run test:unit`
   - `npm run build`
   - `npm run test:eval`
   - `npm audit --omit=dev`
6. Release patch with explicit security notes in changelog.

**DONE WHEN:**
- No critical/high vulnerabilities remain in `npm audit --omit=dev`
- CI is green
- CLI core commands (`setup`, `update`, `push`, `serve`) smoke-tested