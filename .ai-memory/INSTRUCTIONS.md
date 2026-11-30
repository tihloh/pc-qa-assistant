# Project AI memory instructions

For authorized development tasks only:
- Identify provider/account and accepted branch. Check config.yaml for opt-in and read RULES.md. Load the relevant shared and own indexes; then one or two topics and initially at most two chunks per scope. Read other agents only on demand when authorized.
- Consult the accepted private general repository tihloh/ai-memory via authorized access, bootstrap/config or full policy fallback. Never copy its private data here.
- Verify memory against source; distinguish facts, decisions, proposals and unverified behavior. Reuse verified session context; refresh when scope/revision changes.
- Checkpoint durable milestones and corrections only. Before writing read applicable full RULES.md, SYNC.md, TOPICS.md and MEMORY-SIZE.md from accepted upstream, and GOALS.md for system changes. Recheck identity, opt-in, current branch and blob SHAs; deduplicate and record date, stable ID, status, provenance and agent. Commit related files together, verify persisted revision.
- Own namespace only by default; shared/policy changes require approval. No secrets or private personal/user data, screenshots, OCR output, recordings or transcripts. Preserve history; no force-overwrite, no unattended sync, no native memory claims.
- Index/summary <=4096 UTF-8 bytes, rotate at 6144, hard chunk cap 8192. Create chunks only when needed.
