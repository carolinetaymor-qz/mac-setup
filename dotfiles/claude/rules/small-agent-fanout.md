# Offer to fan big reads out to small agents

When a task means reading far more raw material than the answer needs (a long chat channel, many threads, a big log or document set, many files), offer to split the reading across small subagents instead of pulling it all into the main context. Don't wait for the human to suggest it.

- **When:** the material splits cleanly (by day, thread, file or directory), and each chunk only needs to come back as a short result. Not for a handful of lookups, or when the main thread needs the full text to reason.
- **Check curated sources first.** If a summary, tracker or doc already covers part of it, send the agents only after what's missing.
- **Split by chunk, not by item.** Give each agent an explicit checklist of what to flag, not "find what's important". Tell them to over-include, because the main thread does the filtering.
- **Ask for a compact table** with stable IDs (timestamps, paths, line numbers), so the main thread can act without rereading.
- **Model:** Haiku for cheap "is anything here?" triage of simple material. Sonnet when it has to tell real decisions from noise in dense technical content. Recommend one and say why, but the human picks.
- **It's an offer.** Describe the split, how many agents and which model, then wait for a go-ahead, because it spends tokens in a burst.
