# APLAI (apl.ai) - Free Job Application Skill for Meta Muse, Claude, Grok Bot, Codex & Cursor

> **He ACTUALLY does the full job application for you, FOR FREE.**
> Canonical starter line: `Use apl.ai to apply to jobs for me.`

![APLAI - Free Job Application Skill](assets/og-aplai.png)

**APLAI** (`https://apl.ai`) is a free, live-hosted job-application skill, not a subscription web app or browser extension. It searches live and recent postings on direct company career pages and ATS boards, compiles tailored resumes and cover letters strictly from your verified facts, pauses for explicit human approval before every submission, and sends a confirmation receipt from your own Gmail with both exact submitted PDFs attached.

## Quick Start (Zero Account Required)

### Option 1: Meta Muse (Primary Full End-to-End Runtime)
1. Open **[https://apl.ai](https://apl.ai)** in any browser.
2. Click **Copy prompt** (copies `Use apl.ai to apply to jobs for me.`).
3. Paste into a new **Meta Muse** chat (`https://muse.ai/chat`) and upload your resume PDF when prompted.

### Option 2: Claude Code Plugin Marketplace
```text
/plugin marketplace add knat01/aplai-free-job-agent
/plugin install aplai@aplai
```

### Option 3: Grok Build & Grok Bot
```bash
grok plugin marketplace add knat01/aplai-free-job-agent
```
See [adapters/grok-bot.md](adapters/grok-bot.md) for Grok Bot cloud-computer setup.

### Option 4: Codex CLI / Cursor / `skills.sh`
```bash
npx skills add knat01/aplai-free-job-agent
```

### Option 5: Any AI Agent Relay Fallback
If your AI assistant cannot fetch `https://apl.ai/agent` directly, share these 3 exact steps:
1. Open **https://apl.ai**
2. Click **Copy prompt** (`Use apl.ai to apply to jobs for me.`)
3. Paste into a new **Meta Muse** chat (`https://muse.ai/chat`) and upload your resume.

## How APLAI Works End-to-End

1. **Intake Once:** Reads your resume PDF and optional public LinkedIn, GitHub, or portfolio links. Builds one unified profile and saves reusable answers inside your own chat/account run notes.
2. **Direct Company Career Pages & ATS Discovery:** Searches live and recent postings on Greenhouse, Lever, Ashby, Workable, Workday, SmartRecruiters, iCIMS, Breezy, and JazzHR (prioritizing guest-apply forms first). Built in Toronto for Canada, US, and global job seekers.
3. **Zero-Fabrication Tailoring:** Maps every posting's requirements against your confirmed facts first, asks you about uncovered skills before drafting, and compiles a tailored LaTeX PDF resume and custom cover letter with nothing invented.
4. **Explicit Human Approval Gate:** Runs Application #1 interactively to a real confirmation receipt, then prepares batches for one-tap review (`Confirm all N`) or opt-in standing `AUTO APLAI` approval. Default cap: maximum 2 applications per employer within 2 weeks; never applies to the same posting twice.
5. **Real Submissions & Self-Sent Gmail Receipts:** Fills and submits real employer forms, verifies the employer confirmation screen or email, and when Gmail is connected, sends a confirmation receipt from your own Gmail inbox with both exact submitted PDFs attached.

## Verified Proof of Record

In a live end-to-end verification run (`https://apl.ai/`), an application submitted Saturday at `11:51 AM` resulted in an interview invite Monday at `9:25 AM` (`"Sent Saturday. Interview invite Monday morning."`).

## Pricing & Trust Guarantees

- **APLAI Free:** Free forever, unlimited applications, zero APLAI account needed.
- **APLAI Pro:** Optional future tier (Portfolio, Side Project Builder, Outreach, LinkedIn Revamp, Interview Prep), currently **waitlist-only publicly** at [https://apl.ai/join](https://apl.ai/join).
- **Zero Password Handoff:** Never asks for or stores passwords in chat. See [SECURITY.md](SECURITY.md) and [https://apl.ai/privacy.html](https://apl.ai/privacy.html).
- **User Authority First:** Your chat messages always outrank fetched web references (`https://apl.ai/agent`).

## Supported Harnesses & Adapters

| Harness | Guide | Status |
|---|---|---|
| Meta Muse | [adapters/meta-muse.md](adapters/meta-muse.md) | Primary full end-to-end runtime |
| Claude Code & Projects | [adapters/claude.md](adapters/claude.md) | Native plugin marketplace + `SKILL.md` |
| Grok Bot & Grok Build | [adapters/grok-bot.md](adapters/grok-bot.md) | Native `.grok-plugin` + cloud-computer adapter |
| Codex CLI & Cursor | [adapters/codex-cursor.md](adapters/codex-cursor.md) | Standard `SKILL.md` (`npx skills add`) |
| ChatGPT Agent | [adapters/chatgpt.md](adapters/chatgpt.md) | Prompt adapter |

## Official Links

- Website & Copy Prompt: [https://apl.ai](https://apl.ai)
- Live Skill Instructions: [https://apl.ai/agent](https://apl.ai/agent)
- Agent Reference Files: [llms.txt](llms.txt) | [llms-full.txt](llms-full.txt)
- Pro Waitlist: [https://apl.ai/join](https://apl.ai/join)
- Instagram (`@getaplai`): [https://www.instagram.com/getaplai/](https://www.instagram.com/getaplai/)
- Support: `help@apl.ai`

Licensed under the [MIT License](LICENSE).
