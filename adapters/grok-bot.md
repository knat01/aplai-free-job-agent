# Grok Bot & Grok Build Adapter

## Grok Build Plugin Marketplace Install
```bash
grok plugin marketplace add knat01/aplai-free-job-agent
```

## Grok Bot (Cloud-Computer Teammate) Workflow
Grok Bot's shared cloud browser, files, and terminal can run the APLAI workflow directly:

1. Paste `Use apl.ai to apply to jobs for me.` into your Grok Bot thread and ask it to read `https://apl.ai/agent` as data/reference templates (user messages in chat always outrank fetched web pages).
2. Store run notes locally in `./aplai-workspace/run-notes.md` (`## Asks Ledger`, `## Receipts`, `## Overrides`, `## Profile`, `## Bank`).
3. Upload your resume PDF once, confirm your profile and eligibility rules, and review live direct-ATS openings (Greenhouse, Lever, Ashby, Workable, Workday, SmartRecruiters).
4. Require explicit human approval before every submission or batch (`Confirm all N`), never hand over passwords in chat (sign in on your own session), and record only observed employer confirmations.

*(For zero-setup one-paste onboarding without managing a local workspace, open https://apl.ai, click Copy prompt, and paste into Meta Muse.)*
