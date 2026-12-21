# Tidy a messy existing folder

Read only when Max asks to put a folder or project in order («наведи порядок в проекте», «приведи папку в порядок»; global skill `tidy-project` points here), or asks to check that the project memory works (then only the last section).

Goal: the same work, no lost file or decision, one set of rules that do not contradict each other. No code rewrites or improvements (fixing a path that a move broke is part of the job). Write 1–3 "done when" lines and a short checklist first. Change only that folder. Local commits are part of this procedure; pushing is not. Templates (`AGENTS.md`, `PROJECT.md`, `DESIGN.md`, `REFERENCES.md`) lie in the pack that holds this file; read them from there.

A project that already has its own memory files keeps them: merge and extend, never replace them with blank templates. Extra memory files (a decision log, a status file) stay and go into the memory table of the new `AGENTS.md`.

## 0. Protect secrets, then checkpoint (this order)

1. Find secret files **by name only**, never open them: `.env*`, `*.key`, `*.pem`, `*.p12`, `*.pfx`, `secrets/`, `credentials*`, `*service-account*`, `.mcp.json` and `mcp.json` in any folder (`.vscode/`, `.cursor/` …), `.codex/config.toml`, `.claude/settings.local.json`.
2. **Before any `git add`**, append to `.gitignore` (create it if missing, keep its lines): the patterns above plus `node_modules/`, `dist/`, `build/` and tool caches or indexes (e.g. `.repowise/`).
3. Git already there: check `git ls-files` for the secret names. A secret already tracked → stop and tell Max the path: removing it from history and changing the key are his decision.
4. `git add -A -n` (dry run) and read the names and sizes. Secret-looking or very large files (video, archives, layered sources) → `.gitignore`, run again. Ordinary images stay in: that is what makes moves reversible. A subfolder with its own `.git` is a separate project: add it to `.gitignore` too (otherwise `git add` fails or records an empty link), say so, and do not move it until its own history is checked.
5. Checkpoint:
   - Git with commits: `git switch -c tidy`, `git add -A`, commit «before tidy».
   - No Git, or Git without commits: `git init` if needed, `git add -A`, commit «before tidy» on the current branch **first**, then `git switch -c tidy` (the other way round leaves the main branch empty).

No copy of the whole folder next to it (it duplicates secrets and clutters the projects root). Ignored files are not in the checkpoint: move them only as listed in the step 3 table, which is the way back. Max wants a separate backup → ask where.

A key noticed inside an ordinary file: report the path, never the value. It is now in local history, so nothing gets pushed until Max decides.

## 1. Inventory

Names, sizes and first lines only; skip dependencies and build output. Find duplicates by content (hash), not by name. One table: what it is, where it should go. List separately:

- every rules file (`CLAUDE.md`, `.claude/CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `GEMINI.md`, README with rules, instruction notes);
- several projects in one folder;
- hidden links: one part reads another's files, database or scripts;
- whether something was changed directly on a server and is missing here (ask, do not connect);
- whether another chat or app is working in the folder (files changed in the last hour, a running session) → ask Max to pause it before anything moves.

## 2. Contradictions

Turn the rules into a list of facts ("run it like this", "never do that"). Compare them with each other, with the pack's rules, with Max's global rules and with what is really in the folder. A conflict is: two versions of one rule, a general rule that belongs to one part, or a rule about something that no longer exists (a missing file, folder or skill).

- The project's confirmed practice beats a pack default (widths, folders, file roles): write only the project's version, no question.
- What the files themselves prove (there is code, a folder is gone) is fixed without a question. A decision that was later reopened gets a new entry in the log saying so.
- Everything else = one question with options and a recommendation, asked one at a time. Do not choose yourself; a file date does not show which is current. Until answered, keep both, marked «⚠ conflict».

## 3. Plan, then Max's OK

Show one table «было → станет» and wait for «ок». Nothing is deleted: unneeded or unclear items go to `archive/`.

## 4. Move in small pieces

After each piece check that it still runs (paths, start command, tests if any). Broke → put it back and say so. In append-only logs old paths stay as history: add one new entry with the moves instead of rewriting.

## 5. One set of rules, then memory

- Copy old rules files to `archive/` with the date first, under names agents do not load as rules (`AGENTS-old.md`, never `AGENTS.md` / `CLAUDE.md`), then merge into one `AGENTS.md`; root `CLAUDE.md` = `@AGENTS.md`, and no second `.claude/CLAUDE.md`. A rule for one part stays in a short `AGENTS.md` inside that part.
- Order inside `AGENTS.md`: the style card at the top (design projects; global rule), then pack rules, then a `## Project rules` section with everything specific to this project (a later template update keeps it).
- No dead pointers: a pack rule that points to a file, folder or skill the project does not have → copy the file in or drop the rule.
- Skills and reference sources: leave them to Max's global rules; name only what this project really differs in.
- Do not touch `.claude/settings*.json`, hooks, permissions or agent memory outside the folder.
- Fill `PROJECT.md`, `DESIGN.md`, `REFERENCES.md` from what is there; mark guesses as guesses.
- Run the check below, commit «tidied». Merging into the main branch is Max's decision.
- Report in 6–8 lines: before, after, moved, conflicts resolved and still open, where the checkpoint is.

## Fresh-reader check

Tests whether a new chat can work from the files alone. One read-only sub-agent (pass a model: `sonnet`) gets only the folder path and: «Read `AGENTS.md` and only what it tells you to read. Answer: what is this project, where is what, how to run or check it, what is next. Quote where you found each answer. Then list any two statements that contradict each other and any path or skill named that does not exist.» Wrong or missing answer, or a real contradiction → fix the files, not the question. No sub-agents available → give Max this text for a new chat, or say the check was not done.
