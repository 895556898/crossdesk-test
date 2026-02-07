# Task completion checklist
- Ensure changed modules still compile with `xmake b -vy crossdesk`.
- If behavior changed, validate key runtime path with `xmake r crossdesk` (manual smoke test).
- Update README/docs when feature scope changes.
- Keep cross-platform implications in mind when editing shared interfaces.
- Review git diff for accidental edits before finalizing.