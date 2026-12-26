# Bot Team Skills

> **Tiếng Việt:** Bộ skill dùng chung cho một đội bot AI: vận hành lưu trú ngắn hạn (STR), thiết kế UI, kỹ thuật và kiểm thử, quản lý dự án, quản lý bộ nhớ và token, marketing, video và tài liệu. Các skill vận hành dùng chỗ trống dạng `{PLACEHOLDER}` để mỗi đội tự điền tên, bot, tòa nhà và nhóm của mình. Repo không chứa mật khẩu, mã cửa hay dữ liệu khách thật.

A shared library of **Agent Skills** (`SKILL.md` folders) for a team of AI bots. It covers short-term rental (STR) and hospitality operations, UI design, engineering and verification, project management, memory and token hygiene, marketing and outbound, video, and documents. Works with Grok Bot, Claude, Cursor, and Codex.

**53 skills.** The STR skills are written for any team: names, bots, properties, systems and groups are placeholders like `{OWNER_NAME}` or `{PROPERTY_NAME}` that you fill in once.

## Skill index

### STR / Hospitality Ops

| Skill | Use when / what it does | Source |
| --- | --- | --- |
| [`str-guest-reply`](skills/str-guest-reply/SKILL.md) | Use when drafting clear, polite guest replies for short-term rental or serviced apartment stays (check-in, mid-stay requests, check-out, or complaints). | Custom (MIT) |
| [`str-guest-messaging`](skills/str-guest-messaging/SKILL.md) | Use when writing or sending short-term rental guest messages (pre-arrival, check-in, mid-stay, check-out, review, or issue replies) in English or Vietnamese. | Custom, generalized (MIT) |
| [`guest-chat-sweep-and-reply`](skills/guest-chat-sweep-and-reply/SKILL.md) | Use when sweeping short-term rental guest groups on WhatsApp for unanswered guest messages and replying to the routine ones on the host's behalf. | Custom, generalized (MIT) |
| [`towel-and-trash-reply`](skills/towel-and-trash-reply/SKILL.md) | Use when a short-term rental guest asks for fresh towels, toilet paper, or where to throw away trash; reply directly without asking the owner. | Custom, generalized (MIT) |
| [`room-photos-check-in-ask`](skills/room-photos-check-in-ask/SKILL.md) | Use when a guest sends photos of the room on their check-out day: treat them as checked out and send the existing review request form. | Custom, generalized (MIT) |
| [`str-complaint-reply`](skills/str-complaint-reply/SKILL.md) | Use when a short-term rental guest complains (broken amenity, cleanliness, noise, refund demand, review threat, cancellation) or causes damage: reply per Airbnb rules … | Custom, generalized (MIT) |
| [`str-checkout-guide-and-timing`](skills/str-checkout-guide-and-timing/SKILL.md) | Use when sending the short-term rental check-out guide (checkout reminder + clip) to guests checking out tomorrow (the ops bot 17:30), recording confirmed check-out … | Custom, generalized (MIT) |
| [`str-cleaning-schedule-draft`](skills/str-cleaning-schedule-draft/SKILL.md) | Use when drafting, updating, reminding about, or posting the daily cleaning schedule for a short-term rental property (afternoon draft and arrival time table … | Custom, generalized (MIT) |
| [`str-daily-staff-tasklist`](skills/str-daily-staff-tasklist/SKILL.md) | Use when building the next-day in/out list for the owner or the consolidated daily task list for staff (today's check-outs, review asks rounds 1/2/3, guest groups and … | Custom, generalized (MIT) |
| [`str-passport-intake-and-sync`](skills/str-passport-intake-and-sync/SKILL.md) | Use when checking, collecting or uploading passport/visa/entry-stamp/CCCD images for short-term rental guests checking in today (the ops bot 16:00), logging "ready for … | Custom, generalized (MIT) |
| [`str-residence-declaration-vn`](skills/str-residence-declaration-vn/SKILL.md) | Use when declaring guests' temporary residence in Vietnam on the Bộ Công an site (tbltkbtt.bocongan.gov.vn, Vietnam's public government portal) from passport/visa images … | Custom, generalized (MIT) |
| [`str-review-followup-and-recovery`](skills/str-review-followup-and-recovery/SKILL.md) | Use when tracking short-term rental review asks lần 1/2/3 for guests who checked out (the ops bot 13:00 list for staff), checking the reviews group for reviewed guests … | Custom, generalized (MIT) |
| [`str-offhours-checkin-and-ops-digest`](skills/str-offhours-checkin-and-ops-digest/SKILL.md) | Use when reconciling short-term rental off-hours check-in cards with the reconciliation bot on Telegram (the reporting bot 15:50) and sending the owner the card table … | Custom, generalized (MIT) |

### Design & UI

| Skill | Use when / what it does | Source |
| --- | --- | --- |
| [`ui-ux-pro-max`](skills/ui-ux-pro-max/SKILL.md) | UI/UX design intelligence for web, mobile, and desktop. This skill should be used when designing, building, reviewing, or fixing interfaces, including pages, components … | nextlevelbuilder/ui-ux-pro-max-skill (MIT) |
| [`emil-design-eng`](skills/emil-design-eng/SKILL.md) | Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. Use when … | emilkowalski/skills (MIT) |
| [`animate`](skills/animate/SKILL.md) | Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which tool, which … | emilkowalski/skills (MIT) |
| [`review-animations`](skills/review-animations/SKILL.md) | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. Default to flagging; approval is earned. | emilkowalski/skills (MIT) |
| [`break-ui`](skills/break-ui/SKILL.md) | Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fields, huge counts, zero items, long labels … | emilkowalski/skills (MIT) |
| [`fix-layout-shift`](skills/fix-layout-shift/SKILL.md) | Find and fix every layout shift in an app — content that jumps when fonts, images, or data arrive, buttons that move right before you click them, text that changes width … | emilkowalski/skills (MIT) |
| [`ui-research`](skills/ui-research/SKILL.md) | Research a UI question before building — open the products, open-source components, and docs that solve it best, measure what they do (states, keyboard, motion, copy) … | emilkowalski/skills (MIT) |
| [`prototype`](skills/prototype/SKILL.md) | Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote the one that feels … | emilkowalski/skills (MIT) |
| [`mobile-native`](skills/mobile-native/SKILL.md) | Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels installed. Covers sticky hover … | emilkowalski/skills (MIT) |

### Engineering & Debugging

| Skill | Use when / what it does | Source |
| --- | --- | --- |
| [`verification-before-completion`](skills/verification-before-completion/SKILL.md) | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before … | obra/superpowers (MIT) |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes | obra/superpowers (MIT) |
| [`code-review-expert`](skills/code-review-expert/SKILL.md) | Expert code review of current git changes with a senior engineer lens. Detects SOLID violations, security risks, and proposes actionable improvements. | sanyuan0704/sanyuan-skills (MIT) |
| [`verification-loop`](skills/verification-loop/SKILL.md) | Verify coding changes with project-pinned build, type, lint, test, security, and diff checks. Use when verifying work after completing a feature or refactor, before … | affaan-m/ECC (MIT) |
| [`webapp-testing`](skills/webapp-testing/SKILL.md) | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend functionality, debugging UI behavior, capturing browser … | anthropics/skills (Apache-2.0) |

### Project Management

| Skill | Use when / what it does | Source |
| --- | --- | --- |
| [`project-status-report`](skills/project-status-report/SKILL.md) | Generate project status reports with RAG status, milestones, risks, blockers, resource utilization, and executive summaries | w95/awesome-claude-corporate-skills (MIT) |
| [`sop-builder`](skills/sop-builder/SKILL.md) | Create Standard Operating Procedures with step-by-step workflows, RACI matrices, process maps, approval chains, and version control | w95/awesome-claude-corporate-skills (MIT) |
| [`task-management`](skills/task-management/SKILL.md) | Simple task management using a shared TASKS.md file. Reference this when the user asks about their tasks, wants to add/complete tasks, or needs help tracking commitments. | w95/awesome-claude-corporate-skills (MIT) |
| [`writing-plans`](skills/writing-plans/SKILL.md) | Use when you have a spec or requirements for a multi-step task, before touching code | obra/superpowers (MIT) |
| [`executing-plans`](skills/executing-plans/SKILL.md) | Use when executing an implementation plan in the current session as the implementer yourself — your human partner chose inline execution, or no subagent tool is available | obra/superpowers (MIT) |

### Memory & Token Hygiene

| Skill | Use when / what it does | Source |
| --- | --- | --- |
| [`token-budget-advisor`](skills/token-budget-advisor/SKILL.md) | Offer a choice of response depth (25%/50%/75%/100%) with token estimates before answering, then answer at that level. Use when the user asks to control response length … | affaan-m/ECC (MIT) |
| [`context-budget`](skills/context-budget/SKILL.md) | Routes live context checks to the native Codex or Claude Code meter without scanning files, and performs a bounded static component audit only when explicitly requested. … | affaan-m/ECC (MIT) |
| [`agent-memory`](skills/agent-memory/SKILL.md) | Use when an agent keeps relearning the same correction, CLAUDE.md has grown unreadable, or you need to trace where a remembered rule came from. Promotes facts through … | alirezarezvani/claude-skills (MIT) |
| [`handoff`](skills/handoff/SKILL.md) | Compact the current conversation into a handoff document for another agent to pick up, referencing existing artifacts (PRDs, plans, ADRs, issues, commits, diffs) by path … | alirezarezvani/claude-skills (MIT) |
| [`memory-management`](skills/memory-management/SKILL.md) | Two-tier memory system that makes Claude a true workplace collaborator. Decodes shorthand, acronyms, nicknames, and internal language so Claude understands requests like … | w95/awesome-claude-corporate-skills (MIT) |

### Marketing, Content & Outbound

| Skill | Use when / what it does | Source |
| --- | --- | --- |
| [`copywriting`](skills/copywriting/SKILL.md) | Use when writing or rewriting marketing copy for a page, listing, ad, or message, or when choosing which headline, promise, or message to lead with. | coreyhaines31/marketingskills (MIT) |
| [`social`](skills/social/SKILL.md) | Use when planning or writing organic social content: posts, threads, carousels, content pillars, repurposing, engagement, or a weekly posting plan. | coreyhaines31/marketingskills (MIT) |
| [`prospecting`](skills/prospecting/SKILL.md) | Use when finding and qualifying prospects or leads for outreach, or deciding who to target first, which buying signal to use, and where to find them. | coreyhaines31/marketingskills (MIT) |
| [`cold-email`](skills/cold-email/SKILL.md) | Use when writing or planning cold outreach: cold emails, follow-up sequences, subject lines, deliverability, LinkedIn outreach, cadences, or reply handling. | coreyhaines31/marketingskills (MIT) |
| [`customer-research`](skills/customer-research/SKILL.md) | Use when gathering or synthesizing customer research (interviews, surveys, reviews, support tickets, public posts) to find pains, triggers, and the customer's own words. | coreyhaines31/marketingskills (MIT) |
| [`content-calendar`](skills/content-calendar/SKILL.md) | Use when building a sustainable content calendar or posting rhythm: cadence per platform, recurring content slots, named series, anchor dates, and reactive room. | social-media-skills/skills (MIT) |
| [`hook-writer`](skills/hook-writer/SKILL.md) | Use when writing or improving the opening hook of a video, caption, carousel, thread, title, or email subject line. | social-media-skills/skills (MIT) |
| [`internal-comms`](skills/internal-comms/SKILL.md) | Use when writing internal communications such as status reports, 3P (progress, plans, problems) updates, leadership or project updates, company newsletters, FAQs, or … | anthropics/skills (Apache-2.0) |

### Video & Creative

| Skill | Use when / what it does | Source |
| --- | --- | --- |
| [`video`](skills/video/SKILL.md) | Use when producing a marketing video or choosing how to make one: screen recording, AI-generated footage, AI avatar, editing/repurposing, or templated programmatic video. | coreyhaines31/marketingskills (MIT) |
| [`short-form-video-script`](skills/short-form-video-script/SKILL.md) | Use when writing a short-form vertical video script for TikTok, Instagram Reels, or YouTube Shorts: hook, beats, on-screen text, spoken lines, timing, and loop. | social-media-skills/skills (MIT) |
| [`tiktok-growth`](skills/tiktok-growth/SKILL.md) | Use when diagnosing why a TikTok account or video is not growing, or planning how to grow it through completion, rewatches, search, and consistent posting. | social-media-skills/skills (MIT) |
| [`kling`](skills/kling/SKILL.md) | Use when writing prompts or shot plans for Kling AI video: text-to-video, image-to-video, multi-shot sequences, motion control, or keeping a character consistent across … | social-media-skills/skills (MIT) |
| [`ai-short-film-pipeline`](skills/ai-short-film-pipeline/SKILL.md) | Use when planning, generating, assembling, reviewing, or delivering an AI-generated short film built from several acts (character locks, reference stills, dub-first dialogue, stills approval gate, video takes, audio mix, act joining, masters, and cloud delivery). | Custom (MIT) |
| [`video-code-studio`](skills/video-code-studio/SKILL.md) | Use when breaking down a reference video shot by shot, reverse-engineering image/video prompts, remaking a video to match the original, directing code-only animation (Remotion, Canvas, Manim, Three.js, FFmpeg), or picking from a catalog of 662 open-source video skills. | [zhenbai123/GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills) (MIT) |

### Documents

| Skill | Use when / what it does | Source |
| --- | --- | --- |
| [`docx`](skills/docx/SKILL.md) | Use when creating, reading, editing, or converting Word documents (.docx/.dotx), including formatting, tables, images, tracked changes, and comments. | anthropics/skills (Apache-2.0) |
| [`pdf`](skills/pdf/SKILL.md) | Use when reading, extracting, creating, merging, splitting, rotating, watermarking, encrypting, OCR-ing, or filling forms in PDF files. | anthropics/skills (Apache-2.0) |

## Install

Each skill is a folder under `skills/` with a `SKILL.md` and, sometimes, `references/`, `scripts/`, `examples/`, or `LICENSE.txt`. Copy the whole folder, not just `SKILL.md`.

- **Grok Bot:** add the skill folder to your bot's skills library, or copy it into the workspace the bot reads skills from.
- **Claude:** upload or copy the folder into Claude Skills (personal or project skills). In Claude Code, put it in `.claude/skills/<skill-name>/`.
- **Cursor:** put the folder in `.cursor/skills/<skill-name>/` in your project.
- **Codex:** put the folder in the skills directory Codex reads (for example `~/.codex/skills/<skill-name>/`).

`ui-ux-pro-max` runs Python 3 scripts from its own folder, for example `python3 scripts/search.py "boutique hotel" --design-system`. No extra packages are needed.

## Customize placeholders

1. Copy [`templates/team-config.example.yaml`](templates/team-config.example.yaml) to `templates/team-config.yaml` (git-ignored).
2. Fill in your own people, bots, property, systems and group names.
3. In the STR skills, replace each `{PLACEHOLDER}` with your value, or keep the placeholders and let the bot read your config file.

Placeholder groups:

| Group | Placeholders |
| --- | --- |
| People | `{OWNER_NAME}`, `{STAFF_NAME}`, `{BACKUP_STAFF_NAME}`, `{ACCOUNT_OWNER}` |
| Bots | `{OPS_BOT_NAME}`, `{REPORT_BOT_NAME}`, `{RECONCILE_BOT_NAME}` |
| Property | `{PROPERTY_NAME}`, `{BRAND_NAME}`, `{SECONDARY_PROPERTIES}`, `{UNIT_FORMAT}`, `{CITY}`, `{CITY_VI}`, `{OFFICE_ADDRESS}`, `{OFFICE_UNIT}`, `{OFFICE_MAILBOX}`, `{CARD_MAILBOX}`, `{LUGGAGE_ELEVATOR}`, `{LUGGAGE_ELEVATOR_VI}`, `{TIME_TABLE_NAME}` |
| Systems and files | `{PMS_NAME}`, `{PMS_URL}`, `{OPS_DRIVE_FOLDER}`, `{TEMPLATES_PATH}`, `{COMPLAINT_LOG_PATH}` |
| Groups | `{STAFF_GROUP}`, `{CLEANING_GROUP}`, `{REVIEWS_GROUP}`, `{SUPPORT_GROUP}`, `{CHECKIN_GROUP}`, `{DAMAGE_FEE_GROUP}` |
| Secrets (fill only at send time) | `{WIFI_PASSWORD}`, `{DOORCODE}`, `{OFFICE_DOORCODE}` |
| Per-message fields | `{GUEST}`, `{UNIT}`, `{FLOOR}`, `{DETAIL}`, `{MISSING}`, `{ITEM}`, `{ISSUE}`, `{TIME}` |

## Safety

This repository contains no real passwords, door codes, Wi-Fi credentials, phone numbers, email addresses, guest data, staff names, or private links. Access details stay as placeholders and should be filled only when a message is sent, from your own private access list. `tbltkbtt.bocongan.gov.vn` is Vietnam's public government portal for temporary residence declarations.

## License

Original skills and adaptations in this repository are released under the [MIT License](LICENSE), Copyright (c) 2026 Phúc Phan Cao.

Skills imported or adapted from other projects keep their upstream licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the [`licenses/`](licenses/) folder. `docx`, `pdf`, `internal-comms`, and `webapp-testing` are Apache-2.0 and include their own `LICENSE.txt`.
