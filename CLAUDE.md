# CLAUDE.md

## Before working
- Read `README.md` (what the tool does) and `features.md` (detailed specs).
- Build one feature at a time, in the order in `features.md` → "Build order".
- A feature is done only when every acceptance criterion in `features.md` passes.
- When a feature is done, check it off in the README roadmap.

## Rules
- Python 3.10+. Dependencies: `requests`, `pyperclip`, the standard library. Ask before adding others.
- All AI calls go through `generator/ai.py`. Nothing else calls `claude` directly.
- Never commit `data/` (it holds private post history).
- Errors shown to the user are plain English with a fix, never raw stack traces.
- Keep v2 features (listed at the bottom of `features.md`) out until v1 is done.

## Testing
- `python -m pytest`
- Tests must not call the real AI or GitHub. Mock `generator.ai` and `generator.github`.

## Claude Hub tracking

Barik tracks his tasks in the Google Sheet **Claude Hub** (spreadsheet ID `1VGFa_r5Gu4AACaI4LA5t74qtVWpOv7eGDeT96fQpY9A`), tab **Projects**. This repo's rows are the ones where `Project or goal` is **"LinkedIn content generator"**. Use the Google Sheets connector.

- **At the start of a session,** read this project's rows so you know what's open.
- **When your work finishes a task,** update its row before you end your turn:
  - `Done` → TRUE
  - `Done on` → today's date, `YYYY-MM-DD` (America/Denver)
  - `Details` → a short note on what was done (add the PR link if there is one)
- **Partial progress:** add a note to `Details`, but leave `Done` unchecked.
- **A follow-up Barik has to do himself** (run something on his desktop, review a branch, a step only he can do): add a new row with the same `#`, `Project or goal` and `Type`, `Done` FALSE, the right `Device` (blank = phone, `Computer`, or `Desktop` for SolidWorks/NX/ParaView/Cubit/MOOSE), and a new unique `ID` (`P-` plus 6 lowercase letters/digits).
- Find columns by header name and rows by `ID`, never by position. Re-read the sheet right before writing, because Barik and other agents edit it too.
- Don't delete, reorder or rename rows. Don't touch other projects' rows, other tabs, or the archive tabs.
- If the Sheets connector isn't available, say so at the end of your reply and list which row IDs should be updated and how.
