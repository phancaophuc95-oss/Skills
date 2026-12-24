---
name: ai-short-film-pipeline
description: Use when planning, generating, assembling, reviewing, or delivering an AI-generated short film built from several acts (character locks, reference stills, dub-first dialogue, stills approval gate, video takes, audio mix, act joining, masters, and cloud delivery).
---

# AI short-film pipeline

A production recipe for AI short films made act by act, possibly across several movies or episodes. It keeps characters, props and continuity stable, spends video credits only on approved shots, and delivers finished cuts with a clean mix. Names in `{BRACES}` are placeholders for your own project.

Templates and checklists: [references/checklists-and-templates.md](references/checklists-and-templates.md).

## Ground rules

- The Story Bible (`bible.md`) is the single source of truth. Update it after **every** act, including open flags.
- Nothing goes to video generation until its stills and prompts pass the approval gates.
- Judge continuity against the lock-blocks and approved references, not against memory.
- Record every deviation (upscaled acts, replaced shots, known drift) in the Bible and the delivery note.

## Step 1: Story Bible and lock-blocks

1. Create or open `bible.md`: logline, act list with status, characters, locations, props, continuity states, locked export spec (aspect ratio, frame rate, codec, target loudness such as `-14 LUFS` or `-16 LUFS`), open flags, and delivery plan.
2. Write lock-blocks in `locks.md`, one per character: face, hair, outfit, headgear, and the props that belong to that character only.
3. State prop ownership explicitly, e.g. "{SHARED_PROP} belongs to {CHARACTER_B} only; never put it on {CHARACTER_A}".
4. Record persistent state changes as locks once they happen, e.g. "{CHARACTER_A}'s jacket stays torn, scar remains visible, or accessory light stays off from Act VI onward". Carry them into every later act and movie.
5. Paste the matching lock-block into every shot prompt.
6. Run a linter (`promptlint.py`) on all prompts before generation. It should fail when a lock-block is missing or altered, a prop is assigned to the wrong character, or a persistent state is missing or reverted.

## Step 2: Location-specific reference stills

1. Build a reference pack with approved stills per character **and per location or outfit state**.
2. Attach the reference that matches the shot's location and state.
3. If a returned reference is a near-copy of another location or an earlier state, reject it and regenerate. Never reuse a mismatched reference to save time.

## Step 3: Dub-first audio

1. Write the dialogue for the act.
2. Record or generate every dialogue line **before** any video clip, with a fixed voice per character.
3. Measure each line's duration and plan shot length around it.
4. Keep the timing of the picture fixed to the edit; never stretch video to fit voice pauses (see Step 6).

## Step 4: Contact-sheet gate (before video credits)

1. Generate stills for every planned shot and lay them out on a contact sheet, labelled by shot.
2. Check each still against the lock-blocks and location references: face and likeness, outfit, headgear up or down, prop ownership, persistent states, figure scale in frame, and any stray objects or marks on the character.
3. Get explicit approval from the human reviewer. Flagged stills are fixed or redesigned and re-approved.
4. Only approved stills move to video generation.

## Step 5: Video generation

1. Generate clips from approved stills, with the dubbed line as the timing target.
2. When the generator supports long takes, use the 15-second take prompt format (see references): one take, clear beats, lock-block repeated, camera and framing stated.
3. Check framing scale so characters are not too small to read.
4. Watch for drift during the take: hood or headgear lowered, props swapped or dropped, outfit changes, and lip-sync sliding off the dubbed line.
5. Regenerate failed takes, capping retries at **2 attempts per shot** before rewriting the prompt, adjusting the still, or escalating to the human reviewer (prevents runaway credit spend). Do not patch drift silently.

## Step 6: Act assembly and audio mix

1. Assemble the act with `assemble.sh` (or your editor): approved takes in order, dubbed dialogue, music bed, titles or chapter cards.
2. Set the music bed **15–16 dB under the dialogue**. At 8–12 dB under, music is too loud; at 18 dB or more under, the music disappears.
3. Do **not** retime the picture to match pauses in the voice track. It produces unnatural slow motion. Trim or pad audio, or adjust the edit, instead.
4. Check lip-sync and continuity across cuts.
5. Keep one ducking rule (**15–16 dB** under dialogue) across every project config, template, and mixing script so acts stay consistent.

## Step 7: 480p review cut

1. Export a 480p review cut of the act with `export.sh`.
2. Review it for story, continuity, dialogue, lip-sync, and mix. Log flags in the Bible.
3. Fix and re-review at 480p before committing to a 720p or 1080p master.
4. If any act is later upscaled (e.g. 720p to 1080p), say so in the Bible and the delivery note.

## Step 8: Multi-act join and gain audit

1. When all acts of a movie are approved, join them with `join_acts.py`.
2. Drop redundant teasers and end cards between acts; keep chapter-card starts only if the plan calls for them.
3. Match acts by **exact labels**, never by substring. A substring match (e.g. a label containing "credit") can pick the wrong entry.
4. Verify **every act's gain setting** in the join manifest after joining, and compare each act's measured loudness in the joined file with its approved act export. A join bug can silently drop an act's gain/normalization adjustment (or reset a linear gain multiplier to `0`), leaving that act silent or markedly quieter than its peers. (Note: `0 dB` is unity gain / unchanged level, not silence.)
5. Watch the joined file end to end and check audio levels at every act boundary.

## Step 9: Master export, delivery, and Bible update

1. Export the master using the locked spec from `bible.md` (resolution, aspect ratio, frame rate, codec, target loudness). Record runtime, resolution, and file size.
2. Check end credits: if the music is CC BY, show **one** clean CC BY credit line after the end card, not repeated per act.
3. Plan delivery at the start of the project, not at the end. Know the target `{REMOTE_FOLDER}` and any single-file size cap (for example 100 MiB on some upload paths).
4. If a master or backup archive exceeds the cap, split it into parts and ship a `SHA256SUMS` file so each part can be verified.
5. Upload with `drive_copy.sh` (or your upload tool), then confirm the file landed in the intended folder. A wrong folder counts as not delivered.
6. Do not hold finished cuts back; upload each approved master when it is ready.
7. Update `bible.md` with the finished act or movie, its flags, and lessons for the next one.

## Reusable script roles

Implement these with your own tools (ffmpeg, Python, cloud CLIs); the names describe roles.

| Script | Role |
| --- | --- |
| `promptlint.py` | Fails prompts with missing or altered lock-blocks, wrong prop ownership, or lost persistent states |
| `assemble.sh` | Builds one act from takes, dubbed lines, music bed at 15–16 dB under dialogue, and cards |
| `export.sh` | Exports 480p review cuts and final masters with consistent settings |
| `join_acts.py` | Joins approved acts by exact label, keeps a per-act gain column, and reports each act's gain for audit |
| `drive_copy.sh` | Uploads masters to `{REMOTE_FOLDER}`, checks size caps, splits large files with `SHA256SUMS`, verifies the destination |
