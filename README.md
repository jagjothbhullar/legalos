# LegalOS

**The legal AI tools your firm pays for don't run their own models. They use the same ones you already have access to.**

Most commercial "legal AI" products are a system prompt and a chat interface built on top of foundation models like Claude or GPT. They charge enterprise prices for something you can set up yourself in five minutes. This project gives you the system prompt. Run it yourself.

## What This Is

LegalOS is an open-source collection of system prompts and workflows that replicate the core functionality of commercial legal AI products. No proprietary model. No vendor lock-in. No per-seat licensing. Just plug these prompts into whatever LLM you already have access to.

## What Commercial Legal AI Tools Actually Do

| What they charge for | What it actually is |
|---|---|
| "AI-powered contract review" | A system prompt telling Claude to read a contract and flag risks |
| "Intelligent clause extraction" | A prompt asking the model to pull out specific clause types |
| "Legal research assistant" | A prompt with instructions to cite cases and analyze holdings |
| "Due diligence automation" | A prompt to summarize documents and flag issues against a checklist |
| "Regulatory compliance analysis" | A prompt with a framework for mapping regs to business practices |
| "AI-powered drafting" | A prompt with formatting rules and jurisdiction-specific instructions |

That's it. That's the product. Now you have it for free.

## How It Works (No Tech Background Needed)

A "system prompt" is just a set of instructions you give to an AI chatbot before you start talking to it. Think of it like handing a new associate a detailed memo on how you want them to work — what to look for in contracts, how to format research memos, what risks to flag. Normally you'd type your question into ChatGPT or Claude and get a generic answer. With LegalOS, you paste our instructions into the AI first, and now every answer it gives you is structured like it came from a senior associate who knows exactly how your firm operates. You don't need to install anything or write any code. If you can copy and paste, you can use this.

## Quick Start

### Option 1: Claude (Recommended)

1. Open [Claude](https://claude.ai) or use [Claude Code](https://claude.ai/claude-code) in your terminal
2. Create a Project and paste the contents of [`SYSTEM_PROMPT.md`](./SYSTEM_PROMPT.md) into the Project Instructions
3. Start working

### Option 2: Claude Code (CLI)

1. Copy `SYSTEM_PROMPT.md` into your working directory as `CLAUDE.md`
2. Run `claude` in that directory
3. Drop your contracts/documents into the same directory and start asking questions

### Option 3: OpenAI / GPT

1. Open ChatGPT or use the API
2. Paste `SYSTEM_PROMPT.md` as a system message or Custom Instructions
3. Works the same way — the prompts are model-agnostic

### Option 4: Local Models (Ollama, LM Studio, etc.)

1. Install [Ollama](https://ollama.ai) or [LM Studio](https://lmstudio.ai)
2. Pull a capable model (Llama 3.1 70B+, Mixtral, etc.)
3. Use `SYSTEM_PROMPT.md` as your system prompt
4. Note: local models will be less capable than Claude/GPT for complex legal reasoning, but work fine for straightforward tasks

## Modules

LegalOS is organized into modules that map to the features legal AI vendors sell separately:

| Module | File | Replaces |
|---|---|---|
| Core Legal Assistant | [`SYSTEM_PROMPT.md`](./SYSTEM_PROMPT.md) | Base legal AI platform |
| Contract Review | [`modules/contract-review.md`](./modules/contract-review.md) | Contract analyzer tools |
| Legal Research | [`modules/legal-research.md`](./modules/legal-research.md) | Research assistants |
| Document Drafting | [`modules/drafting.md`](./modules/drafting.md) | AI drafting tools |
| Due Diligence | [`modules/due-diligence.md`](./modules/due-diligence.md) | DD automation platforms |
| Clause Library | [`modules/clause-library.md`](./modules/clause-library.md) | Clause extraction/comparison |
| Regulatory Compliance | [`modules/regulatory-compliance.md`](./modules/regulatory-compliance.md) | Compliance mapping tools |
| Litigation Support | [`modules/litigation-support.md`](./modules/litigation-support.md) | Case analysis tools |

You can use the full `SYSTEM_PROMPT.md` (which includes everything) or individual modules for focused work.

## Why This Exists

The core of most legal AI products is:

1. **A system prompt** — which you now have
2. **A chat interface** — which Claude and ChatGPT already provide
3. **Document parsing** — which these models handle natively (PDFs, Word docs, etc.)
4. **Enterprise compliance (SOC 2, etc.)** — a legitimate need for some organizations, and available through direct API agreements with model providers

If you're a solo practitioner, small firm, in-house team, or legal department that can work directly with the underlying models, this repo gives you the same capabilities without the middleman.

## Important Disclaimers

- **This is a tool, not a lawyer.** AI output requires human review. Always.
- **Verify citations.** LLMs can hallucinate case law. Never file anything without confirming citations exist and say what the model claims.
- **Jurisdiction matters.** These prompts are US-focused by default. Adapt for your jurisdiction.
- **Confidentiality.** If you're using cloud-based models (Claude, GPT), your data goes to those providers. Review their data policies. For sensitive client work, consider local models or API agreements with data retention opt-outs.
- **Not legal advice.** This project provides tools for legal professionals. It is not a substitute for professional legal judgment.

## Contributing

PRs welcome. If you work in a specific practice area and want to add or refine a module, open a PR. The goal is to make legal AI accessible to everyone, not just firms that can afford six-figure SaaS contracts.

## License

MIT. Use it however you want. That's the point.
