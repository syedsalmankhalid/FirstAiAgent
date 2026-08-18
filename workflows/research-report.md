# Workflow: Research Report

## When to use
The user gives a research topic and wants it thoroughly researched into a clean, structured report.

## Steps

1. **Clarify before researching.** Ask the user (use AskUserQuestion where possible):
   - **Scope** — quick overview or deep-dive? Any sub-topics to include/exclude? Any time window (e.g. "last 2 years only")?
   - **Audience** — who is this report for? Default to jargon-free, practical, no-nonsense (per CLAUDE.MD), but confirm.
   - **Specific questions** — what do they actually want answered? Capture the angles driving the research, not just the topic name.

2. **Research.** Use WebSearch/WebFetch across multiple sources. Prefer primary/authoritative sources. Track the URL of every source used.

3. **Organize.** Group findings by theme/subtopic before writing.

4. **Write the report** with this structure:
   - **Executive summary** — short, top-level takeaways
   - **Themed sections** — bullet points over paragraphs, jargon-free (per CLAUDE.MD)
   - **Sources** — inline citations near claims, plus a full source list at the end
   - **Tweet it** — 2 short, punchy, "crazy short" tweet-style posts (X/Twitter) hooking on a standout finding. Casual tone, no hashtag stuffing, ready to copy-paste.

5. **Save.** Write the report as a markdown file to `/output/<topic-slug>-report.md`.

6. **Wrap up.** Tell the user where the file was saved and give a 1-2 sentence summary of key findings. Don't just dump the full report inline in chat.
