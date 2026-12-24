# Checklists and templates

Placeholders in `{BRACES}` are filled per project.

## 1. Story Bible skeleton (`bible.md`)

```markdown
# {PROJECT_NAME} — Story Bible

## Logline
{ONE_SENTENCE_STORY}

## Movies and acts
| Movie | Act | Title | Status | Runtime | Resolution | Notes / flags |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | I | {ACT_TITLE} | planned / stills / approved / assembled / delivered | | 480p review / 720p / 1080p | e.g. upscaled from 720p |

## Characters
- {CHARACTER_A}: {LOOK}, {OUTFIT}, {VOICE}
- {CHARACTER_B}: {LOOK}, {OUTFIT}, {VOICE}

## Prop ownership
- {SHARED_PROP}: belongs to {CHARACTER_B} only

## Persistent state changes
| Since | Character | State |
| --- | --- | --- |
| Movie 1, Act VI | {CHARACTER_A} | {STATE_CHANGE, e.g. jacket torn / scar visible / light off} |

## Locations and references
| Location | Reference stills | Used in |
| --- | --- | --- |

## Locked export and audio spec
- Aspect ratio / resolution: {e.g. 16:9, 1920x1080}
- Frame rate / codec: {e.g. 24 fps or 30 fps, H.264 / AAC}
- Target integrated loudness: {e.g. -14 LUFS or -16 LUFS}
- Music bed: 15–16 dB under dialogue
- No retiming picture to voice pauses
- Retry cap: max 2 regenerations per shot before prompt rework or human escalation

## Delivery plan
- Target folder: {REMOTE_FOLDER}
- Single-file cap: {SIZE_CAP, e.g. 100 MiB}
- Split large files with SHA256SUMS: yes / no

## Open flags
- [ ] {ACT}: {ISSUE}

## Change log (append after every act)
- {DATE}: Act {N} finished — {WHAT_CHANGED}
```

## 2. Character and prop lock-block template (`locks.md`)

```text
[LOCK {CHARACTER_A}]
Face: {FACE_DESCRIPTION}
Hair: {HAIR}
Outfit: {OUTFIT_DETAILS}
Headgear: {HOOD / HELMET / HAT} — {UP or DOWN}, stays {UP or DOWN}
Own props: {PROP_LIST}
Never carries: {PROPS_OWNED_BY_OTHERS}
Persistent state: {e.g. jacket torn, scar visible, accessory light off} (since {MOVIE/ACT})
Voice: {VOICE_ID}

[PROP OWNERSHIP]
{SHARED_PROP}: {CHARACTER_B} only
```

Linter checks (`promptlint.py`): lock-block present and unchanged; no prop from another character; persistent states match the Bible for this act; location reference matches the shot's location.

## 3. 15-second take prompt template

```text
{LOCATION}, {TIME_OF_DAY}, {LIGHTING}. 15-second single take.
[LOCK {CHARACTER_A}] ... [/LOCK]
Framing: {WIDE / MEDIUM / CLOSE} — {CHARACTER_A} fills about {FRACTION} of frame height.
0–5 s: {BEAT_1}
5–10 s: {BEAT_2}
10–15 s: {BEAT_3}
Dialogue (dubbed): "{LINE}" — mouth moves in sync with this line.
Keep: headgear {UP/DOWN}, {OWN_PROPS} in hand, {PERSISTENT_STATE}.
Camera: {MOVE}.
```

Review each take for: figure scale, headgear or hood drift, prop drift, outfit drift, lip-sync, and continuity with the neighbouring shots.

## 4. Pre-video stills and likeness gate

- [ ] Every planned shot has a still on the labelled contact sheet.
- [ ] Face and likeness match the approved character reference.
- [ ] Outfit, colours and headgear match the lock-block.
- [ ] Props are held only by their owners.
- [ ] Persistent state changes are visible (or correctly absent before they happen).
- [ ] No stray marks or objects on the character.
- [ ] Location matches the location-specific reference; no near-copy of another location.
- [ ] Figures are large enough in frame to read.
- [ ] Shot prompts pass `promptlint.py`.
- [ ] Human reviewer approved the sheet; flagged stills were fixed and re-approved.

## 5. Audio, join and export QA

Audio
- [ ] All dialogue recorded or generated before video (dub-first).
- [ ] Music bed 15–16 dB under dialogue, measured, not guessed.
- [ ] Picture not retimed to voice pauses; no slow-motion artefacts.
- [ ] Lip-sync holds through each take.

Join
- [ ] Acts matched by exact label.
- [ ] Every act's gain checked in the manifest and by measured loudness at each boundary.
- [ ] No redundant teaser or end cards between acts.
- [ ] Whole joined file watched end to end.

Export and delivery
- [ ] 480p review cut approved before 720p/1080p master.
- [ ] Upscaled acts noted in the Bible and delivery note.
- [ ] Runtime, resolution, frame rate and file size recorded.
- [ ] One clean CC BY credit line after the end card, if CC BY music is used.
- [ ] Master within the single-file cap, or split with `SHA256SUMS`.
- [ ] Uploaded to the intended `{REMOTE_FOLDER}` and verified there.
- [ ] Finished cuts not held back.
- [ ] `bible.md` updated after the act.

## 6. Common failure modes and fixes

| Failure | Cause | Fix |
| --- | --- | --- |
| Stray object, accessory, or mark on a character | Lock-block missing or not enforced in the prompt | Repeat the lock-block in every prompt; lint prompts; check stills at the gate |
| Prop given to the wrong character | Prop ownership not stated | Add an explicit ownership line and a "never carries" line; lint for it |
| Headgear or hood lowered mid-take | Drift during long takes | State headgear position in the prompt; check takes; regenerate |
| Characters too small in frame | Framing scale not specified | State framing and figure size in the prompt; reject tiny figures |
| Lip-sync drifts from the line | Video generated without timing to the dubbed line | Dub first; regenerate (max 2 retries) or re-cut the shot |
| Reference is a near-copy of another location | Reference pack reused across locations | Keep location-specific references; reject near-copies |
| Music drowns dialogue | Bed only 8–12 dB under dialogue | Duck to 15–16 dB under dialogue |
| Music disappears | Bed ducked 18 dB or more | Raise the bed to 15–16 dB under dialogue |
| Conflicting ducking numbers across scripts or configs | Multiple mixing settings left around | Keep one ducking rule (15–16 dB) across all scripts and project configs |
| Unnatural slow motion | Picture retimed to voice pauses | Keep picture timing; trim or pad audio instead |
| Acts drop out or turn quiet in the joined file | Substring label match picked the wrong entry and lost the act's normalization/gain (or zeroed its linear multiplier) | Match exact labels; audit every act's gain and measured loudness after joining |
| Master upload rejected | File over the single-file cap (e.g. 100 MiB) | Split into parts with `SHA256SUMS`; plan this at project start |
| Finished films not uploaded, or uploaded to the wrong folder | Delivery left to the end, destination unchecked | Plan delivery at the start; verify the target folder after upload |
| Bible lags behind the cut | Bible not updated per act | Update `bible.md` after every act, including open flags |
| Credits repeated or messy | Credit added per act | One clean CC BY credit line after the final end card |
