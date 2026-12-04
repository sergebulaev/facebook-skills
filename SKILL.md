---
name: facebook-marketing
description: "Plan, draft, audit, and publish posts for a Facebook Page. Use when the user wants to write a short punchy Page post or a longer story post, remove AI tells from a draft, reverse-engineer the hook from a high-share Page post, draft replies to comments on their Page, or plan a week of Facebook Page content. Page posts publish via the Publora API. User provides notes or a Facebook Page post URL, the skill drafts, the user approves, then it publishes."
---

# Facebook Pages Marketing Skills

A bundle of 8 focused skills for Facebook Page content ops in 2026. Each skill
drafts, waits for your approval, and only then posts to your Facebook Page
through the
[Publora API](https://publora.com/?utm_source=github&utm_medium=skill&utm_campaign=facebook-skills);
with no key it hands back a copy-paste block.

This file describes the bundle for catalogs and for agents that load a whole
repo as one skill. The skills do not depend on it: each `skills/*/SKILL.md`
reads the rules it runs on from `references/` itself.

## When to use this bundle

- **Writing a short punchy Page post or a longer story post** -> use `fb-post-writer`
- **Removing AI tells from a draft, or auditing it before posting** -> use `fb-humanizer` (rewrite plus `--mode audit` pre-publish review, which folds in the post-audit sub-tool)
- **Checking a draft against your own rules, building those rules, or learning from what you changed before posting** -> use `fb-humanizer` with `--mode judge`, `--mode rubric-setup` or `--mode learn`
- **Repurposing a LinkedIn post, X thread, blog, or newsletter into a native Page post** -> use `fb-repurposer`
- **Reverse-engineering the hook from a high-share Page post** -> use `fb-hook-extractor`
- **Drafting replies to comments on your Page's posts** -> use `fb-engagement-drafter`
- **Planning a week of Facebook Page content** -> use `fb-content-planner`
- **Auditing and rewriting the Page itself (name, cover, About, CTA button, pinned post)** -> use `fb-page-optimizer`
- **Reading a Page's stats (yours or a competitor's) or the commenters on a post from real data** -> use `fb-audience-insights`
- **Working out what you actually have to say, or having nothing concrete for a draft to use** -> use `fb-humanizer --mode interview`. It interviews you and fills the Story Bank every writing skill reads before drafting.

## Where the rules live

| File | Holds |
|---|---|
| `references/voice-rules.md` | the voice rules every draft follows |
| `references/operating-rules.md` | the approval flow, how to run `lib/`, URL shapes, known gotchas |
| `references/memory.md` | where your Voice Profile, Story Bank, rules (**rubric.md**) and approved posts live, so an update never wipes them; which rule wins |
| `references/source-grounding.md` | `[MY TAKE]` for opinions you did not give, quotes word for word |
| `references/hook-formulas.md`, `references/algorithm-heuristics.md` | the research the skills draw on |
| `references/untrusted-content.md`, `references/mcp-read-layer.md` | reading other people's posts safely, and on claude.ai |

## Setup

Nothing is required: with no keys every skill works in draft-only mode. A
`PUBLORA_API_KEY` and `FACEBOOK_PLATFORM_ID` in `.env` turn on posting and
scheduling, `APIFY_TOKEN` turns on reading Page stats and commenters, and
`FB_SKILLS_CUSTOM_POSTER` points the skills at your own poster instead.
Details: `README.md` and `.env.example`.
