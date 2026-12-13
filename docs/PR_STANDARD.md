# Pull Request Standard

## Before Creating an Upstream PR

### Upstream Rules
- [ ] Read `CONTRIBUTING.md` and relevant developer docs.
- [ ] Inspect recent accepted PRs in the same subsystem.
- [ ] Confirm required tests and formatting/static-analysis commands.
- [ ] Confirm issue-linking and commit-message conventions.

### Diff Audit
- [ ] Every changed file is necessary.
- [ ] No unrelated refactor or formatting churn.
- [ ] No debug output.
- [ ] No local IDE/environment files.
- [ ] No credentials, tokens, private URLs, or personal paths.
- [ ] Generated/lock files changed only when required.
- [ ] Public API behavior is intentionally changed, if changed at all.

### Validation
- [ ] Original reproduction demonstrated before patch.
- [ ] Regression passes after patch.
- [ ] Relevant module tests pass.
- [ ] Project-required checks pass.
- [ ] Risk-specific tests completed or explicitly documented as not applicable.

## Documentation-Only Changes

When a patch changes documentation without changing executable behavior, adapt the validation checklist to the claim rather than reporting unrun tests as passing:

- Verify referenced paths, commands, options, and examples against the current repository or authoritative upstream documentation.
- Check Markdown rendering, internal links, and terminology consistency where applicable.
- Record which checks were performed, and mark runtime or regression tests as not applicable only when no executable behavior changed.
- If a command or example cannot be verified, identify it as unverified instead of asserting that it works.
- Keep existing branch protection, review, and CI requirements in force.

## PR Narrative

A strong PR description should answer:

1. **Problem** — What observable behavior is wrong?
2. **Root cause** — Why does it happen?
3. **Fix** — What invariant/behavior does the patch restore?
4. **Tests** — How was the defect reproduced and the fix validated?
5. **Scope** — What intentionally was not changed?

Prefer concise, falsifiable claims over promotional language.

## Patch Shape

Prefer:
- one problem,
- one coherent patch,
- one regression test,
- minimal API surface change.

Avoid bundling cleanup simply because the affected file was already open.

## After Submission

Track:
- CI
- review comments
- requested changes
- maintainer reasoning
- merge/close outcome
- release inclusion if relevant

If maintainers reject the implementation, record whether the root-cause analysis was still valid and what architectural constraint changed the preferred solution.
