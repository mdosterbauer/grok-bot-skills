---
name: "Verify Before Deliver"
description: "use this before marking any file, deliverable, handoff, proposal, or factual claim \"done\" or presenting it to the user — runs a lean verification pass on backups, saved artifacts, timestamps, vetted proposals, and verified sources"
---
# Verify Before Deliver

Run this quick gate before telling the user a deliverable is done, forwarding another assistant's proposal, or reporting how an earlier result was produced.

## 1. Files, uploads, and deliverables
- **Backup before overwrite:** Before replacing or editing an existing file in cloud storage or a shared folder, save a dated backup copy first unless the user explicitly said to overwrite in place.
- **Verify the saved artifact:** Confirm the file landed at the exact destination path by reading it back, checking its size, or matching its hash against the local copy. Never assume an upload or move succeeded without checking the destination.
- **Check paired timestamps:** When a project has both a source file and a compiled, exported, or generated artifact, compare their modified times. If the compiled/exported file is older than the source save, flag the gap instead of calling the pair verified.
- **Clean external deliverables:** Confirm no credentials, API keys, placeholder values, or internal assistant wording leaked into anything meant for outside readers or clients.

## 2. Handoffs and proposals from other assistants
- **Vet before relaying:** Do not blindly forward another assistant's plan, draft, or recommendation to the user. Check it line by line against live paths, naming rules, locked constraints, and edge cases.
- **Take a clear stance:** Note any collisions, omissions, or risky assumptions you caught, and tell the user plainly whether you agree with the plan before asking them to approve it.

## 3. Claims, numbers, and past work
- **Verify from records, not recall:** Before stating which model, tool, script, or assistant produced an earlier result — or quoting counts, totals, prices, or statuses — check transcripts, logs, files, or live tool results first.
- **Separate verified from inferred:** State what you actually inspected and what you could not inspect (for example, an encrypted file, an unreachable service, or a cached copy). Never paper over a gap.

## 4. Final delivery gate
- Say **"done"** only once the end state is verified end to end.
- Otherwise name the real state (**drafted**, **saved**, **partially verified**, **waiting on recompile**, **blocked**) and state the exact remaining gap in one plain line.
