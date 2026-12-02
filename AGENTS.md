# Guidance for AI coding agents

Public source for Memorycam: a Nokia N900 photo is pulled to a Mac, CLIP matches it to an older archive photo, and a thermal printer prints both as separate slips. The images are the output; do not generate captions, prompts or explanations of what a pair means. Read `README.md` before changing anything; history is in `docs/progress.md`.

Current state: the daily pair and N900 phone printing work; the owner desk and guest site (milindanand.com/memory-cam) live outside this repository. See the README status table.

## Working rules

- Make the smallest requested change and preserve existing work.
- Never commit photos, screenshots containing them, passwords, credentials, network addresses, model caches, chat archives or private notes. Runtime data stays under git-ignored `private/`; the Pictures library stays out of Git too. Do not add private desk or guest-site code, signed artifacts or service addresses.
- Keep verified results and proposals separate. A passing offline check does not prove phone connectivity, matching quality or physical printing; mark unavailable physical checks as unverified.
- The N900 runs BusyBox `ash`: phone-side commands must be POSIX `sh`.
- Use `HostKeyAlgorithms=+ssh-rsa` only for the legacy N900 SSH server.
- N900 photo dates are unreliable early on. Do not rewrite original metadata.
- Preserve source photos and refuse overwrites. Record failures instead of weakening a check.
- AI-assisted commits end with the model's `Co-Authored-By:` trailer; `ATTRIBUTION.md` is required and lists the format.

## Change and check loop

1. State the behavior wanted and the evidence that will count as success.
2. Inspect callers and existing checks, then make the smallest complete change.
3. Run `scripts/check.sh`. For new transfer or matching logic, add a test in `tests/` that fails without the change.
4. For hardware or model work, also observe it in that environment.
5. Add a short, truthful entry to `docs/progress.md`.
6. Before committing, inspect the staged diff and tracked files for private data.
