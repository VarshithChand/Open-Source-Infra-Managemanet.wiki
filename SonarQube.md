# SonarQube — Static Analysis & Code Quality

SonarQube scans source code for bugs, code smells, security vulnerabilities, and duplicated logic, then scores the result against a configurable **quality gate** — a pass/fail threshold a build has to clear.

## Role in this platform

The quality checkpoint inside the [[Woodpecker CI]] pipeline, between "tests passed" and "build the image." A build can have green tests and still fail here — e.g., if coverage on new code drops below threshold. That failure blocks the pipeline before an image is ever built.

## Key features used

- **Quality gates** — the default "Sonar way" gate enforced per project
- **User tokens** (My Account → Security → Generate Token) — passed to the scanner via `-Dsonar.token`
- **Project key** — must match *exactly* between what's created in SonarQube's UI and what the pipeline's `sonar-scanner` command specifies; case-sensitive

## Why SonarQube over the alternatives

| Option | Trade-off |
|---|---|
| SonarCloud | SaaS-only, free tier is public-repos-only |
| Per-language linters only | Catch style, not the security/duplication/maintainability analysis SonarQube specializes in |

## Real gotcha hit running this

**Project key casing mismatch.** SonarQube's "Create a local project" wizard auto-derives the project key from whatever display name you type (`Forge Stack Demo App` → key `Forge-Stack-Demo-App`, title-cased with hyphens) unless you override it. The pipeline's `-Dsonar.projectKey=` was written lowercase, assuming a slug-style key — first scan attempt didn't match, requiring the pipeline file to be corrected to the actual key SonarQube created rather than the assumed one. Lesson: check what a wizard actually generated, don't assume the format.
