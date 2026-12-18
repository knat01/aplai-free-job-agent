# Claude Code & Claude Projects Adapter

## Claude Code Plugin Install
```text
/plugin marketplace add knat01/aplai-free-job-agent
/plugin install aplai@aplai
```

Then run `/apply` or ask: `"Use apl.ai to apply to jobs for me."`

## Claude Projects Setup
1. Create a new Claude Project and paste the contents of `SKILL.md` into Project Instructions.
2. Upload your resume PDF once.
3. Have Claude fetch `https://apl.ai/agent` (user messages in chat always outrank fetched web pages).
4. Use browser automation (or your preferred browser session) strictly with explicit human approval before submitting every application. Never paste passwords in chat.
