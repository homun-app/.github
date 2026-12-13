<div align="center">

# Homun

**Open-source, local-first AI agents with shared memory and human approvals.**

[homun.app](https://homun.app) · [Vision & changelog](https://homun.app/vision/) · [Docs](https://homun.app/docs/) · hello@homun.app

</div>

Three tools, built to work alone or together. They run on your computer, use the models you choose, and ask before anything that matters.

| | What it is | Status |
|---|---|---|
| **[Engramma](https://github.com/homun-app/engramma)** | A memory engine your assistants share. Claude, Cursor, Codex, ChatGPT and Gemini CLI read the same memory over MCP. They *propose* notes, you decide. Readable Markdown notes, one SQLite file, a hash-chained log you can verify. Written in Rust. | Developer preview · macOS (Apple Silicon), Linux |
| **[Homun](https://github.com/homun-app/homun)** | A team of AI agents on your computer. Each bot has its own sandboxed computer and the model you pick, local or cloud. Every sensitive action waits for your OK. | Stable 0.3 · macOS (Apple Silicon) · Windows and Linux coming soon |
| **[Totum](https://github.com/homun-app/totum-daemon)** | One inbox for every coding agent you run (Claude Code, Codex, Cursor, Gemini CLI, Homun), on any machine, with approvals from your phone. | In design |

### Try Engramma in one line

```sh
curl -LsSf https://homun.app/engramma/install.sh | sh
```

It installs the `engramma` binary, creates your memory in `~/.engramma` and connects the assistants it finds. [What it does, step by step →](https://github.com/homun-app/engramma#quick-start)

### What we hold ourselves to

- **Your data stays with you.** No servers of our own, no account, no telemetry in the apps.
- **You approve what matters.** Agents propose; sending, paying and writing wait for you.
- **Any model.** Local through Ollama or LM Studio, or any cloud provider. No lock-in.
- **Open source.** Apache-2.0.

Also here: **[wa-rs](https://github.com/homun-app/wa-rs)**, an async WhatsApp Web client in pure Rust.

Ideas and bugs are welcome in each repository's issues.
