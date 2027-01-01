# Agent bootstrap

- If `.agent-system/agent-knowledge` is not initialized, run `git submodule update --init -- .agent-system/agent-knowledge`; stop and report if that fails.
- At session start, read `index.md`, `README.md`, `steering/agent-bootstrap-rules.md`, and `steering/session-workflow.md` under `.agent-system/agent-knowledge/wiki/`.
- Then read `.agent-system/local/wiki/index.md` if it exists. Local knowledge and policy take precedence over shared guidance.
- Once per work session, check whether the shared wiki pin can advance. Check GitHub only if authorized; otherwise use any cached upstream `main` ref and say that freshness is unverified. If a newer descendant is known, suggest a pin-update PR and summarize relevant changes if available. Keep working from the existing pin unless the user approves an update.
- For HTML5 presentation migration or authoring, consult the [local deck guide](README.md#building-and-migrating-html5-decks).
