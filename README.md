# ModAssembly

**Three friends, one Minecraft modpack, three votes to add a mod.**

[Open ModAssembly](https://modassembly.modassembly-trio.workers.dev) · [Mobile feed](Feed.png) · [CurseForge integration](#curseforge-integration)

ModAssembly is an invitation-only web app for Minecraft Java Edition. We built it to keep mod suggestions, discussions and decisions together across playthroughs. Each season starts with a Minecraft version, a mod loader and an empty list.

![Desktop catalog showing Create and related projects for Minecraft 1.21.1 on NeoForge](Catalog.png)

*The screenshots show the Russian interface with local test accounts and live Modrinth results. The app requires a Telegram login and a group invitation.*

## From discovery to a shared decision

<img align="right" width="190" src="Feed.png" alt="Mobile feed with a Create card, personal skip and vote buttons">

**Find a mod.** Browse by category or search by name. The catalog starts with the season’s Minecraft version and loader. Each card credits the author and links to the original project.

**Propose it.** Swipe right or choose the vote button. If a friend already suggested the same project, your vote goes on the existing proposal. Swipe left to skip a card for yourself. You can revisit skipped cards later.

**Decide together.** Discuss a proposal and review the votes. A mod joins the pack when all three members agree. Each season keeps its own decision history.

**Example** — In the screenshots, two test users are looking at Create by simibubi. The desktop view compares related projects while the mobile view shows one suggestion at a time.

<br clear="right">

## CurseForge integration

| Source | Current status |
| --- | --- |
| Modrinth | Live catalog search and project details |
| CurseForge | Manual project links only. Live API access is disabled |

Members can enter a project link and a title themselves. ModAssembly records their suggestions and votes without fetching the linked page. Only Modrinth uses the catalog metadata cache.

The CurseForge adapter has been tested with synthetic responses only. We will not save or cache data obtained through the CurseForge API. Before enabling live search, we will review the approved use case and clarify permitted handling of identifiers with Overwolf. See the [CurseForge API terms](https://support.curseforge.com/support/solutions/articles/9000207405-curseforge-3rd-party-api-terms-and-conditions).

The app currently hosts no mod binaries. Future modpack exports will respect author distribution preferences and platform rules. Where third-party downloads are restricted, members will follow links to the original project pages for manual downloads.

## Project details

- **Funding** — Personal, non-commercial project with no ads, subscriptions or paid features.
- **Technology** — React, TypeScript, Cloudflare Workers, D1 and Telegram sign-in.
- **Roadmap** — Recursive dependency checks, compatibility warnings and modpack export.
- **Repository scope** — Public documentation and screenshots only. Application source code remains private.
