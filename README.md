# AI-Powered Competitor News Monitor & Weekly Digest

An n8n workflow that automatically monitors AI/automation industry news on a weekly schedule, summarizes it with an LLM, and emails a formatted digest.

Built as a take-home assignment for the Junior AI Engineer role at FocusKPI.

## What it does

Every Monday at 9 AM, the workflow:
1. Pulls the latest articles from three RSS feeds
2. Summarizes them with an AI model into a short overview + 3-5 key takeaways
3. Formats the result into a clean HTML digest
4. Emails it out automatically

## Architecture

```
Schedule Trigger (Mon 9 AM)
        │
   ┌────┼────┐
   │    │    │
 HTTP  HTTP  HTTP        <- 3 RSS feeds, fetched in parallel
 (TC)  (VB)  (HF)
   │    │    │
 XML   XML   XML          <- parse each feed into structured items
   │    │    │
   └────┼────┘
        │
     Merge Feeds
        │
   Combine Articles (Code)     <- normalize fields, cap per-source count
        │
   Summarise News (OpenAI)     <- overview + 3-5 key takeaways
        │
   Format Digest (Code)        <- convert to HTML email
        │
   Send Digest Email (Gmail)
```

**12 nodes total:** 1 trigger, 3 HTTP Request, 3 XML parse, 1 Merge, 2 Code, 1 AI, 1 output.

## Sources

| Source | Feed | Why |
|---|---|---|
| TechCrunch | `techcrunch.com/feed/` | Fast-moving startup/industry news, full-text RSS |
| VentureBeat | AI category feed | Enterprise-facing AI coverage, complements TechCrunch |
| Hugging Face Blog | `huggingface.co/blog/feed.xml` | Research/product signal from a major open AI lab, not just journalism |

The mix is intentional — two fast news sources plus one primary-source (lab-published) feed, so the digest isn't just secondhand reporting on the same handful of stories.

## AI prompting approach

**System prompt:**
> You are a competitive-intelligence analyst. From the provided AI / automation industry news items, write a concise executive digest. Output exactly: (1) a one-paragraph overview (2-3 sentences), then (2) a section titled "Key Takeaways" with 3 to 5 bullet points, each a single crisp sentence highlighting the most strategically relevant developments. Use plain text with "-" bullets. Do not invent facts beyond the provided items.

**User prompt:** the combined, per-source-capped article list (title + snippet + link for each), injected dynamically from the upstream Code node.

The "do not invent facts" instruction was deliberate — this is a summarization task, not a creative one, and hallucinated details in a competitive-intelligence digest would be worse than no digest at all.

## Design decisions worth calling out

- **Per-source cap, not a global cap.** Originally the Combine Articles node took the top 15 articles overall, which meant a single high-volume feed could crowd out the other two entirely. Fixed by capping at 5 articles per source before combining, so every feed is guaranteed representation.
- **XML node over manual regex parsing.** Used n8n's built-in XML node to parse RSS instead of hand-written string parsing — fewer edge cases, more maintainable.
- **HTML digest over plain text.** Chose HTML formatting for the final email so key takeaways render as an actual bulleted list and article links are clickable, rather than a wall of plain text.
- **Markdown-header handling.** The AI occasionally returns a `**Key Takeaways:**` style header; the formatting code explicitly detects and renders that as a heading rather than mis-parsing it as a bullet point (a bug caught during testing).

## Testing

Before submission, the workflow was executed end-to-end and the execution data was inspected node-by-node to confirm:
- All three feeds fetch and parse successfully
- Articles from all three sources are represented in the final digest (not just one)
- The AI summarization output shape matches what the formatting code expects
- The email sends successfully

## AI tools used in building this

Built with help from **Claude (Sonnet 5, via claude.ai)** for architecture planning, RSS-parsing and formatting code, prompt design, and debugging — including live execution testing against this workflow through Claude's n8n connector, which surfaced the per-source-cap bug and the markdown-header formatting bug described above. Full chat history is included in this repo (`chat-history.md` / linked separately).

## Files in this repo

- `workflow.json` — exported n8n workflow
- `README.md` — this file
- `screenshots/` — canvas view and a sample digest email
- `chat-history.md` (or link) — AI assistance chat log
