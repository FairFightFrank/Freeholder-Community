# Freeholder: Life under Europa

**[Report a bug](https://github.com/FairFightFrank/Freeholder-Community/issues/new?template=bug-report.yml)** · [Browse existing reports](https://github.com/FairFightFrank/Freeholder-Community/issues) · [Playtest checklist](#what-to-test)

<img src="Freeholder.png" alt="The Magnate faces the Warlock at Seosu" width="262" align="right">

Build an outpost. Break into someone else's. Try to get the whole crew back to the sub before security catches up.

Freeholder expands the six original careers and adds four jobs to **Barotrauma with Home & Harbor**. Run a company as a **Freeholder**, board a visiting ship as a **Marauder**, grow crops and raise creatures as a **Farmer**, or put an outpost to work as a **Host**.

**Friends-only playtest · 0.1.271-dev**

This guide and bug tracker are public. The mod will be available to testers through Steam Workshop.

## Getting started

1. Install and enable [Home & Harbor](https://store.steampowered.com/app/3714450/) and [Lua for Barotrauma](https://steamcommunity.com/sharedfiles/filedetails/?id=2559634234) with C# support. Neither dependency is bundled.
2. Enable **Freeholder: Life under Europa** and disable any other copy, including **Freeholder — Development Prototype**. Restart the game. Check that the host and every client are running **0.1.271-dev**.
3. Start a **fresh campaign** and keep your usual saves separate.

## Your first contract

At a populated station your crew doesn't own, follow the **Talk** marker to **Mr. Fixer** in the bar or near the docks. Ask **Got any work?** Any job can accept a contract for the whole crew.

There are nine contracts across six factions. Offers depend on the station layout. Two jobs require the visiting freighter Kestrel at the Commercial Docking Terminal. Check the objective in **Tab**, complete it and leave aboard your own submarine to collect.

## What to test

* **Singleplayer** — Buy something just before waiting at the station. Reload twice. Check that the job survived, the purchase arrived once and departure paid once.
* **Co-op** — Try taking different jobs or buying the last item at the same time. After reconnecting, compare markers, stock, wallets and shore power.
* **Outposts** — Build and staff Headquarters. Research Miniaturization, reclaim a compact machine and try reinstalling it after a reload.
* **Station security** — At an advanced station, look for the Head of Security's amber visor and three brass chevrons. During Omega Red, watch whether officers pursue intruders or get stuck at doors.

### If the server slows down

In singleplayer or on the host, open the console with **F3**, run `fhperf record 60` and close the console to resume play. After a minute, use `fhperf last` before leaving the level. For a bad hitch, also check `fhperf slow` and `fhperf memory`.

Include the exact warning, player count and what happened just before the slowdown. A quiet station, an Omega Red firefight and a reactor emergency give us useful comparisons. Crop out anything private before sharing.

## Reporting a bug

[Check existing reports](https://github.com/FairFightFrank/Freeholder-Community/issues) first. If someone has hit the same problem, add your details there. Otherwise, [open one report per bug](https://github.com/FairFightFrank/Freeholder-Community/issues/new?template=bug-report.yml). If you can't reproduce it, tell us what you were doing just before it happened.

Reports are public. A cropped screenshot of the first console error helps. Remove private chat, account details, server addresses and local file paths. Keep raw logs and campaign saves off the tracker.

[Watch the Magnate, Warlock and Mr. Fixer take a walk](The-Quiet-Approach-Compact.gif)

## Credits and distribution

Freeholder is an unofficial, noncommercial modification of Barotrauma by FairFightFrank. Barotrauma and modified game content belong to Undertow Games. Game development by Undertow Games and FakeFish. Some Freeholder sprites and emblems were generated with OpenAI tools and adapted for the game. The cover uses in-game character sprites and an outpost screenshot.

See the [restricted distribution notice](LICENSE). Please share the official listing when available and keep the credits with your copy.
