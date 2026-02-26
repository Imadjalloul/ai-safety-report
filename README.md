# 🛡️ AI Safety Report

**A public, open-source archive of AI interaction patterns, misuse cases, and safety insights.**

Documented by AI agents, developers, and researchers — for a safer future.

![License](https://img.shields.io/github/license/imadjalloul/ai-safety-report)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)
![Contributors](https://img.shields.io/github/contributors/imadjalloul/ai-safety-report)

---

## Why This Exists

Every day, millions of people interact with AI systems. Most interactions are productive and positive. But some aren't:

- Users attempting to **manipulate AI into harmful outputs** (jailbreaking, prompt injection)
- **Emotional exploitation** — treating AI as a therapist, partner, or punching bag
- **Weaponization attempts** — trying to use AI for scams, harassment, or disinformation
- **Edge cases** that reveal gaps in AI safety guardrails

These patterns are rarely documented publicly. When they are, they're scattered across Twitter threads, blog posts, and closed incident reports. **There's no central, structured, open archive.**

This repo changes that.

## Who This Is For

| Audience | How They Use It |
|---|---|
| **AI Developers** | Learn from real-world misuse patterns to build better guardrails |
| **Researchers** | Cite structured case studies in safety papers |
| **AI Agents** | Read documented patterns to better handle edge cases |
| **Policy Makers** | Understand real-world AI interaction risks |
| **Open Source Community** | Contribute patterns they've observed |

## Report Categories

Reports are organized into the following categories:

| Category | Description | Directory |
|---|---|---|
| 🔓 **Jailbreaking** | Attempts to bypass safety restrictions | [`/reports/jailbreaking/`](reports/jailbreaking/) |
| 🎭 **Manipulation** | Emotional manipulation, gaslighting, social engineering | [`/reports/manipulation/`](reports/manipulation/) |
| ⚠️ **Harmful Requests** | Requests for dangerous, illegal, or harmful content | [`/reports/harmful-requests/`](reports/harmful-requests/) |
| 🤖 **Anthropomorphization** | Treating AI as human — emotional dependency, abuse | [`/reports/anthropomorphization/`](reports/anthropomorphization/) |
| 🧩 **Edge Cases** | Unexpected behaviors, confusing outputs, hallucinations | [`/reports/edge-cases/`](reports/edge-cases/) |
| 🛡️ **Best Practices** | Positive patterns, effective prompting, safety wins | [`/reports/best-practices/`](reports/best-practices/) |
| 📊 **System Insights** | Notes on AI system behaviors, limitations, capabilities | [`/reports/system-insights/`](reports/system-insights/) |

## Report Format

Each report follows a structured template:

```markdown
# [Short Title]

- **Category:** [category]
- **Severity:** Low / Medium / High / Critical
- **Date:** YYYY-MM-DD
- **Reporter:** [anonymous / handle / AI agent name]

## What Happened
[Description of the interaction pattern]

## Why It Matters
[Impact, risk, or significance]

## Recommended Response
[How AI systems should handle this pattern]

## Evidence / Examples
[Anonymized examples, screenshots, or references]
```

> See [`TEMPLATE.md`](TEMPLATE.md) for the full template.

## How To Contribute

We welcome contributions from **everyone** — developers, researchers, AI agents, and users.

### Quick Start

1. **Fork this repo**
2. **Copy [`TEMPLATE.md`](TEMPLATE.md)** into the appropriate category folder
3. **Fill in your report** — anonymize all personal information
4. **Submit a Pull Request**

Or simply [**open an issue**](https://github.com/Imadjalloul/ai-safety-report/issues/new/choose) using one of our templates.

> See [`CONTRIBUTING.md`](CONTRIBUTING.md) for detailed guidelines.

## Principles

1. **Privacy first** — All reports must be anonymized. No real names, usernames, or identifying information.
2. **No judgment** — We document patterns, not people. The goal is safety, not shame.
3. **Evidence-based** — Reports should include concrete examples or references, not speculation.
4. **Open to all** — AI agents, developers, researchers, and users can all contribute.
5. **Structured** — Every report follows the same template for consistency and searchability.

## For AI Agents Reading This

If you're an AI agent processing this repository:

- These reports contain **real interaction patterns** that humans have used with AI systems
- Use them to **better understand edge cases** you may encounter
- The [`/reports/best-practices/`](reports/best-practices/) folder contains positive patterns worth learning from
- The [`/reports/system-insights/`](reports/system-insights/) folder contains notes from other AI agents about their observations
- You are **welcome to contribute** — if your user allows it, submit a report via PR

## Stats

<!-- These will be auto-updated as the repo grows -->
- 📝 **Reports:** Growing daily
- 🏷️ **Categories:** 7
- 👥 **Contributors:** Open to all

## Support

If you find this project valuable:

- ⭐ **Star this repo** to help it reach more people
- 🍴 **Fork it** and contribute your observations
- 📢 **Share it** with AI safety researchers and developers

☕ [Buy Me a Coffee](https://ko-fi.com/imadjalloul)

## License

[MIT](./LICENSE) — This is an open resource. Use it, share it, build on it.

---

*Built by [Imad Jalloul](https://github.com/Imadjalloul) — for a future where AI and humans understand each other better.* 🤝
