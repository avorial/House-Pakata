# House Pakata

A tabletop roleplaying campaign using **Dune: Adventures in the Imperium**, managed with [CampaignRepo](https://github.com/avorial/CampaignRepo).

## Game System

This campaign uses Dune: Adventures in the Imperium, listed in CampaignRepo's Sci-Fi template catalog. Use the selected game's rulebooks for play and the repository's templates for campaign records; note the edition and house rules in the wiki.

The group's chosen edition and house rules govern play. Campaign notes and templates supplement the rulebooks.

## About the Campaign

An example campaign for CampaignRepo, built from the session notes of a real table: 28 sessions of a new Minor House finding its feet. Start with [the campaign page](wiki/pages/Campaign.md) or [the timeline](wiki/pages/Timeline.md).

This repository holds the campaign's characters, places, factions, session notes, and reference material. Its premise and current situation can be maintained on the campaign home page in `wiki/pages/`.

## What CampaignRepo Does

CampaignRepo turns this repository into a searchable browser-based wiki with linked pages, media, maps, relationship graphs, calendars, sessions, and quests. Owners and GMs can review drafts, keep private notes, and share approved player-facing content through a player portal or public campaign site.

The content remains portable Markdown, YAML, JSON, and media files that can be read without the app.

## Repository Structure

| Path | Contents |
| --- | --- |
| `wiki/pages/` | Wiki pages, characters, lore, and reports |
| `wiki/media/` | Images, maps, and handouts |
| `wiki/templates/` | Game-specific page and character templates |
| `wiki/imports/characters/` | Preserved character import sources |
| `wiki/sessions/` | Session preparation and notes, when used |
| `wiki/quests/` | Quest records, when used |
| `wiki/maps/` | Map records, when used |
| `wiki/campaign.yaml` | Campaign configuration |
| `.campaignrepo/index.json` | Generated navigation manifest |
| `wiki/search/index.json` | Generated search snapshot |

Some folders are created when their tools are first used. Page source and frontmatter remain authoritative; indexes can be rebuilt.

## Editing and Sharing

- Preserve YAML frontmatter when editing wiki pages.
- Use `[[Page Name]]` or `[[Page Name|label]]` for wiki links.
- Reference media with paths such as `/wiki/media/image.png`.
- Player-visible pages need `visibility: players` and `approvalStatus: approved`.
- Wrap private sections in `:::gm` blocks.
- After external file edits or pushes, click **Refresh repo** to reload source, rebuild indexes, and update the open view.
- Use **Repair indexes** in settings or the Health center when generated state needs recovery.

Player visibility applies to CampaignRepo views, not raw repository access. Anyone who can read the repository files can also read GM notes.

## Links

- [Wiki pages](wiki/pages/)
- [Campaign configuration](wiki/campaign.yaml)
- [CampaignRepo setup and documentation](https://github.com/avorial/CampaignRepo)
