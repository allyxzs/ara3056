# Contributing to ARA 3056 · Storyteller · Labyrinths

Thank you for helping the Storyteller tell better labyrinth tales. This is a local-first, trilingual (EN/PT/ES) static page: one `index.html`, no build step, no account, no server.

## Ground rules
- **Local-first, always.** No analytics, no trackers, no network calls for user data. Preferences stay in `localStorage` under the `ara3056:` prefix.
- **Trilingual parity.** Every user-facing string, fact, prompt and oracle answer must exist in English, Portuguese (pt-BR) and Spanish with the same meaning and roughly the same length. A change in one language is incomplete until the other two match.
- **Storyteller voice.** Content turns labyrinths into tales: thresholds, chambers as beats, guardians with bargains, threads with a cost, centers delayed until the climax. Facts must stay accurate; prompts should invite narration, not trivia.
- **Static and self-contained.** Keep everything in `index.html` unless a change clearly belongs in `docs/`, `examples/` or `tests/`.

## Before you commit
1. Open `index.html` in a modern browser and click through EN, PT and ES.
2. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   It checks the page structure, the three locales and the local-first storage keys. CI runs the same command on every push and pull request.
3. If you touched facts or prompts, confirm the counts still match across the three languages.
4. Update `CHANGELOG.md` for user-visible changes, and the matching README files when features change.

## Good contributions
- New labyrinth facts with a source, added in all three languages.
- New story prompts in the Storyteller's vocabulary (threshold, guardian, bargain, thread, center, exit).
- Accessibility fixes: focus states, contrast, keyboard paths through the session flow.
- Documentation in `docs/guide.md` and scenarios in `examples/scenarios.md`, kept in EN/PT/ES parity.

## Pull requests
Keep each pull request to one topic, describe what changed in each language, and paste the output of `node tests/run.mjs`. Small, specific commits are welcome — this series grows one well-told chamber at a time.
