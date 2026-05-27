# Security Policy

## Reporting a Vulnerability

If you find a security issue in this skill, please report it privately so it can be fixed before public disclosure.

**Preferred:** open a [GitHub Security Advisory](https://github.com/RexYen/edm-review/security/advisories/new). This keeps the report private and gives us a place to coordinate a fix.

Please include:

- A description of the issue and the affected file(s) / instruction(s)
- A minimal reproduction (e.g., an HTML snippet or invocation that demonstrates the problem)
- The impact you observed (what the skill does, or what it tricks Claude into doing)

You'll get an acknowledgement within **7 days**. If the issue is confirmed, the fix typically lands within **30 days** and is announced via a new GitHub release.

## Scope

This skill is markdown instructions loaded into Claude's context — it doesn't ship executable code. Concerns that are in scope:

- **Prompt-injection vectors** in `SKILL.md` or `references/*.md` that could manipulate Claude's behavior beyond the skill's stated purpose
- **Misleading instructions** that could cause Claude to modify files, leak data, or take actions outside reviewing EDM HTML
- **Supply-chain risks** — anything that makes the skill unsafe to install or update

Out of scope:

- The recipient-side rules the skill enforces (e.g., "this CSS won't render in Outlook") — those are correctness concerns, not security. File a regular issue.
- Bugs in the user's own EDM HTML.

## Verifying a release

Tagged releases (e.g., `v1.1`) are signed git tags. Pin your install to a tag so you only update when you choose:

```bash
git clone --branch v1.1 --depth 1 https://github.com/RexYen/edm-review.git ~/.claude/skills/edm-review
```
