# AGENTS.md — uae-arabic-documents

**Role:** Shared Arabic / bilingual PDF engineering skill + `verify_pdf` gate for Al Qalam typing work.

## Authority (read in order)

1. Live owner (Habib) in this session, in writing.
2. **[SKILL.md](./SKILL.md)** — when and how to use this skill (always before shipping Arabic PDF output).
3. **QOPS constitution (capability bus):** https://github.com/habib-alqalam/qops/blob/main/AGENTS.md
4. **Kernel north star / Typing Center:** https://github.com/habib-alqalam/agentic-work-kernel/blob/main/MASTER_PLAN.md and https://github.com/habib-alqalam/agentic-work-kernel/blob/main/kernel-v1/src/typing-center/README.md

## This repo

- Keep the engine + UAE layer + references correct; do not grow a second ops platform here.
- Every Arabic or bilingual PDF path must run `verify_pdf()` before human review.
- No secrets. No real customer PII — demos/fixtures stay synthetic or redacted.
