# Tidy a messy existing folder

Read only when Max asks to put an existing folder in order («приведи папку в порядок»), or asks to check that the project memory works (then only the last section).

Goal: the same work, no lost file or decision, one set of rules. No code rewrites or improvements. Run it as Standard or Long mode. Change only that folder. Templates (`AGENTS.md`, `PROJECT.md`, `DESIGN.md`, `REFERENCES.md`) lie in the pack that holds this file; read them from there.

## 0. Protect secrets, then checkpoint (this order)

1. Find secret files **by name only**, never open them: `.env*`, `*.key`, `*.pem`, `*.p12`, `*.pfx`, `secrets/`, `credentials*`, `*service-account*`, `.mcp.json` (often holds keys).
2. **Before any `git add`**, append to `.gitignore` (create it if missing, keep its lines): the patterns above plus `node_modules/`, `dist/`, `build/`.
3. Git already there: check `git ls-files` for names like the above. If a secret is already tracked, stop and tell Max the path: removing it from history and changing the key are his decision.
4. Git already there: `git switch -c tidy`. No Git: `git init`.
5. `git add -A -n` (dry run) and read the names. Secret-looking or very large files (video, archives, layered sources) → `.gitignore`, run again. A subfolder with its own `.git` is a separate project: add it to `.gitignore` too (otherwise `git add` fails or records an empty link), say so, and do not move it until its own history is checked.
6. `git add -A`, commit «before tidy». **Never push.**

No copy of the whole folder next to it (it duplicates secrets and clutters the projects root). Ignored files are not in the checkpoint: move them only as listed in the step 3 table, which is the way back. Max wants a separate backup → ask where.

A key noticed inside an ordinary file: report the path, never the value. It is now in local history, so nothing gets pushed until Max decides.

## 1. Inventory

Names, sizes and first lines only; skip dependencies and build output. One table: what it is, where it should go. List separately:

- every rules file (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `GEMINI.md`, README with rules, instruction notes);
- several projects in one folder;
- hidden links: one part reads another's files, database or scripts;
- whether something was changed directly on a server and is missing here (ask, do not connect).

## 2. Contradictions

Turn the rules into a list of facts ("run it like this", "never do that"). Each conflict (two versions, a general rule that belongs to one part, a rule about something that no longer exists) = one question with options and a recommendation, asked one at a time. Do not choose yourself; a file date does not show which is current. Until answered, keep both, marked «⚠ conflict».

## 3. Plan, then Max's OK

Show one table «было → станет» and wait for «ок». Nothing is deleted: unneeded or unclear items go to `archive/`.

## 4. Move in small pieces

After each piece check that it still runs (paths, start command, tests if any). Broke → put it back and say so.

## 5. One set of rules, then memory

- Copy old rules files to `archive/` with the date first, then merge into one `AGENTS.md` (this pack's rules plus the project rules Max confirmed or the code proves); `CLAUDE.md` = `@AGENTS.md`. A rule for one part stays in a short `AGENTS.md` inside that part.
- Do not touch `.claude/settings*.json`, hooks, permissions or agent memory outside the folder.
- Fill `PROJECT.md`, `DESIGN.md`, `REFERENCES.md` from what is there; mark guesses as guesses.
- Run the check below, commit «tidied». Merging into the main branch is Max's decision.
- Report in 6–8 lines: before, after, moved, conflicts resolved and still open, where the checkpoint is.

## Fresh-reader check

Tests whether a new chat can work from the files alone. One read-only sub-agent (pass a model: `sonnet`) gets only the folder path and: «Read `AGENTS.md` and only what it tells you to read. Answer: what is this project, where is what, how to run or check it, what is next. Quote where you found each answer.» Wrong or missing answer → fix the files, not the question. No sub-agents available → give Max this text for a new chat, or say the check was not done.
