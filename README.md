# claude-skills

Practical [Claude Code](https://docs.claude.com/en/docs/claude-code) skills for reviewing and launching web apps. Each skill is a checklist Claude follows to produce a prioritised written report. They are read-only by default: they report findings and wait for your approval before changing anything.

| Skill | Use it when |
|---|---|
| [supabase-rls-audit](skills/supabase-rls-audit/SKILL.md) | You need to know if a Supabase backend is safe: RLS, policies, keys, storage |
| [stripe-billing-check](skills/stripe-billing-check/SKILL.md) | Before launching paid plans, or when subscriptions drift from your database |
| [ai-built-app-launch-check](skills/ai-built-app-launch-check/SKILL.md) | An app built with Lovable, Replit, Cursor or similar must go to real users |
| [nextjs-sanity-prelaunch-check](skills/nextjs-sanity-prelaunch-check/SKILL.md) | A Next.js + Sanity site is about to go live or has just been migrated |

## Install

Copy the skill folders you want into your skills directory.

**For all your projects:**

```bash
git clone https://github.com/shuja609/claude-skills.git
cp -r claude-skills/skills/* ~/.claude/skills/
```

**For one project:** copy them into `.claude/skills/` inside that project.

Then ask Claude Code something like:

- "Audit the Supabase RLS in this repo."
- "Review our Stripe webhook before we launch."
- "Is this Lovable app ready for production? Give me a list of what blocks launch."
- "Run the pre-launch check on this Next.js and Sanity site."

Claude loads a skill when your request matches its description.

## What to expect

Each skill returns a short report: a verdict, findings ordered by severity, the first fixes to make, and a list of what could not be verified. Secrets are redacted and never printed.

## Limits

- These are review checklists, not security guarantees or a replacement for a professional audit.
- Framework and service defaults change. The skills tell Claude to check current docs, and you should do the same.

## Contributing

Issues and pull requests are welcome, especially fixes for outdated advice or missing checks. Please keep skills free of client names, secrets and personal data.

## License

MIT. See [LICENSE](LICENSE).
