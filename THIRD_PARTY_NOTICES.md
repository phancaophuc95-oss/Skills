# Third-party notices

This repository includes skills copied or adapted from the projects below. Each upstream license text is kept in [`licenses/`](licenses/). Skills from `anthropics/skills` also keep their own `LICENSE.txt` inside the skill folder.

Original skills and the adaptations made here are under the repository [MIT License](LICENSE).

## MIT-licensed sources

| Upstream | Ref (commit) | License file | Skills included | Changes made here |
| --- | --- | --- | --- | --- |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `90606af73c0848bc7d86e011a2e305c83961e0b3` (2026-12-17) | [licenses/MIT-coreyhaines31-marketingskills.txt](licenses/MIT-coreyhaines31-marketingskills.txt) | `copywriting`, `social`, `video`, `prospecting`, `cold-email`, `customer-research` | Product-marketing file checks replaced with a generic brand-context step; upstream "Related skills" lists and vendor-specific publishing notes removed. |
| [social-media-skills/skills](https://github.com/social-media-skills/skills) | `f28cef2b7067ec64e79c9d85421c022c06659e03` (2026-10-15) | [licenses/MIT-social-media-skills.txt](licenses/MIT-social-media-skills.txt) | `short-form-video-script`, `hook-writer`, `kling`, `content-calendar`, `tiktok-growth` | `short-form-video-script` merges notes from the upstream TikTok and Reels script skills. |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `379cf5c88b5e7978040eb244b8e1ad684e4e63f6` (2026-12-21) | [licenses/MIT-nextlevelbuilder-ui-ux-pro-max-skill.txt](licenses/MIT-nextlevelbuilder-ui-ux-pro-max-skill.txt) | `ui-ux-pro-max` | Runtime subset only (`.claude/skills/ui-ux-pro-max/` without `scripts/tests/`). Font and icon metadata files describe OFL-licensed Google Fonts and MIT-licensed Phosphor icons; no font or icon files are bundled. |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `82d613b20ae1ef6e8c1951232d8f8edabf784f95` (2026-12-17) | [licenses/MIT-emilkowalski-skills.txt](licenses/MIT-emilkowalski-skills.txt) | `emil-design-eng`, `animate`, `review-animations`, `break-ui`, `fix-layout-shift`, `ui-research`, `prototype`, `mobile-native` | None. |
| [obra/superpowers](https://github.com/obra/superpowers) | `522986dabe61efd8bee711a6ffe30df679cf6195` (2026-12-11) | [licenses/MIT-obra-superpowers.txt](licenses/MIT-obra-superpowers.txt) | `writing-plans`, `executing-plans`, `verification-before-completion`, `systematic-debugging` | A short "Bot-team note" appended to `writing-plans`, `executing-plans`, and `systematic-debugging`. |
| [w95/awesome-claude-corporate-skills](https://github.com/w95/awesome-claude-corporate-skills) | `fa794a30d7eb47037aac4b1e40e24c75bb8617af` (2026-12-14) | [licenses/MIT-w95-awesome-claude-corporate-skills.txt](licenses/MIT-w95-awesome-claude-corporate-skills.txt) | `project-status-report`, `sop-builder`, `task-management`, `memory-management` | A short "Bot-team note" appended to `task-management` and `memory-management`. |
| [sanyuan0704/sanyuan-skills](https://github.com/sanyuan0704/sanyuan-skills) | `08b6572ef108f22d4e8a3ecf9182a4bbef097744` (2026-05-11) | [licenses/MIT-sanyuan0704-sanyuan-skills.txt](licenses/MIT-sanyuan0704-sanyuan-skills.txt) | `code-review-expert` | None. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | `88e768f5966094ce7ee163d205ce61c0a566ae31` (2026-12-23) | [licenses/MIT-affaan-m-ECC.txt](licenses/MIT-affaan-m-ECC.txt) | `verification-loop`, `token-budget-advisor`, `context-budget` | A short "Bot-team note" appended to `context-budget`. |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | `40b19f35dbeb989f87fae219f700cbc7af635a61` (2026-12-03) | [licenses/MIT-alirezarezvani-claude-skills.txt](licenses/MIT-alirezarezvani-claude-skills.txt) | `agent-memory`, `handoff` | A short "Bot-team note" appended to `agent-memory`. |

## Apache-2.0 sources

| Upstream | Ref (commit) | License file | Skills included | Changes made here |
| --- | --- | --- | --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | `719bc4d770751e89b8937629f83a2f87bcdef070` (2026-12-22) | [licenses/Apache-2.0-anthropics-skills.txt](licenses/Apache-2.0-anthropics-skills.txt) | `docx`, `pdf`, `internal-comms`, `webapp-testing` | None. Each skill keeps its upstream `LICENSE.txt`. |

## Reviewed, not included

- [msg2ai/vacationrental-team-skills](https://github.com/msg2ai/vacationrental-team-skills) (MIT, `7ecc1f61f74eb6c0c3f0a65caf8b2115f75d60d6`): reviewed for structural ideas only. No text from it is included.
- `anthropics/skills` `doc-coauthoring`: not included, because that skill folder has no `LICENSE.txt` and the repository README says only that "many" skills are Apache-2.0.
- ComposioHQ/awesome-claude-skills: not used, because no license was found.
