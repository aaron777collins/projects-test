# model-relay

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/model-relay)
- [Latest Release: v0.3.0 — API keys, usage tracking, context-tier route tokens](https://github.com/aaron777collins/model-relay/releases/tag/v0.3.0) (December 09, 2026)

## 📊 Project Details

- **Primary Language:** Rust
- **Languages Used:** Rust, JavaScript, HTML, CSS
- **License:** None
- **Created:** December 09, 2026
- **Last Updated:** December 09, 2026

## 📝 About

# model-relay

An owner-prioritized relay that routes OpenAI-compatible chat requests to
outbound local model workers.

Run a small API on a server; attach GPUs around the world as workers; let
each owner get their own machines back first — with transparent preemption,
fast/slow pools, session-sticky prompt caching, and a live dashboard.

```
                        ┌─────────────────────────────┐
   your code / apps     │

