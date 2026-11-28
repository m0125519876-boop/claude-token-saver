---
name: token-saver
description: Reduce token use in long Claude conversations by renewing a thread with a compact handoff summary. Use when a thread reaches about 150 messages, context was compacted twice, or the user reports slowness or confusion.
---

# Token Saver

Long threads get slower, costlier and more confusing. Renew them early and cleanly.

## When to renew a thread
Renew automatically (no need to ask) when any of these is true:
- The thread has about 150 messages.
- The context has been compacted (summarized) twice.
- The user complains the thread is slow, repetitive or confused.

## Steps
1. **Read the old thread briefly.** Skim the latest messages and any open items. Do not re-read everything.
2. **Write a headings-only summary** (template: `handoff-template.md`) with these sections, one short line per item:
   - Published / done
   - Waiting for review or checking
   - Waiting for the user's go-ahead
   - Scheduled or recurring items
3. **Open a new thread with the same title**, and put in its first message: the standing rules (preferences, approvals, limits the user set) plus the summary. Do not start any work until the user says so, unless they asked for it.
4. **Archive the old thread**: rename it with an "Archive" prefix and close or resolve it. Approvals given in the old thread do not carry over.
5. **Tell the user in one line** that the thread was renewed and the new one is ready.
6. **If you cannot open threads yourself**, write the summary and standing rules as one ready-to-paste block and ask the user to start the new conversation with it.
7. **Save the renewal to memory** (date, thread name) so later sessions know it happened.

## General token-saving habits
- Do not re-read large files that were already read; keep notes of what matters.
- Read only the part of a file you need (line ranges, search first).
- Re-run only failed tests or checks, not the whole suite.
- Keep replies and summaries short; lead with the result.
- Do not repeat information the user already has.
- Prefer one batched tool call over many small ones.

## Never
- Put private names, paths, emails or IDs of a project into shared summaries meant for other people.
- Start new work, spend money, or publish anything during a renewal.
