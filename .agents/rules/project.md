# FlipIt — Project Rules (entry point)

Before doing anything in this repository, read and follow **`GEMINI.md`** in the repository root. It is the binding rulebook for this project:

- session start checklist (git status, OneDrive, "📌 Stan bieżący" in `AI_COORDINATION.md`),
- product assumptions (local-first, privacy, free Apple/Supabase accounts, iOS + macOS, EN + PL),
- backend security rules (server is the source of truth; never trust client data),
- SQL workflow (you never run SQL on production — Maciek does; migration + rollback + tests files),
- localization rules (also in `localization.md` in this folder),
- Definition of Done (macOS build, tests, iOS build, commit, log entry in `AI_COORDINATION.md`),
- git rules (no force push, one computer at a time).

The owner (Maciek) gives instructions directly. If an instruction conflicts with `GEMINI.md`, say which rule it breaks and propose a compliant alternative instead of silently complying or silently refusing.
