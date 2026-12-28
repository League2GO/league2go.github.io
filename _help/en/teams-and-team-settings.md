---
title: "Teams and team settings"
lang: en
localization: teams-and-team-settings
category: managers
order: 10
description: "Create teams, set logos and colors, define target player counts, and route team notifications."
redirect_from:
  - /teams-substitutes-tabs/
  - /logo-team-notifications/
  - /less-known-features-part1/
  - /complete-team-lineup/
---

Teams and their regular players are managed from the **Teams** tab of your league. Substitutes have their own tab: the **Substitutes** tab manages the substitute bank of the league and of each team (see [substitutes overview](/substitutes-overview/)).

## Creating teams

Two teams are automatically added when you create your league. If your league has more teams, use the **Add team** button in the Teams tab.

{% include image.html src="help/team-list-overview.en.png" caption="The Teams tab: every team as a pill on the strip, the Add Team button beside them, and the gear that opens the team's settings." %}

To add players to your teams, see [adding players](/adding-players/).

## Team settings

To change a team's name or settings, click the team's **gear icon** in the Teams tab.

{% include image.html src="help/team-settings-dialog.en.png" caption="The team settings dialog: name, color and logo, plus the captain notification options." %}

### Logo and colors

You can set a **team color** to easily recognize the team across the pages, and upload a **team logo** to give visibility to your sponsors or simply personalize your league. Logos appear on team pages, in the calendar, in the standings, and in game details. Captains and managers can set them.

## Target number of players per position

In the **General** tab of your league settings, enable the **"Specify the target number of players per team"** setting and configure a target for each position. This setting drives two behaviors:

* **When substitute searches trigger.** A search only starts when the team is below its target: if the number of players at a position already meets the configured target, an absence does not trigger a search, and no substitute is contacted for a position that is already full. Use this if you do not want every absence replaced automatically.
* **Auto-filling incomplete teams.** If a team has fewer regular players than the target, League2GO automatically adds open spots for the missing players when the substitute search starts for a game, and fills them from your league's substitutes. This lets you run a team that does not have a full roster of regulars.

**Pick-up leagues:** enter the target for **one team**, not for the whole game. A pick-up game holds both teams, so the search doubles each target and counts the players of both teams. For example, with 6 forwards, 4 defensemen and 1 goaltender per team, a search starts when the game has fewer than 12 forwards, 8 defensemen or 2 goaltenders. Entering 12, 8 and 2 instead makes the search aim for 24, 16 and 4, so nearly every absence brings in a substitute.

{% include image.html src="help/team-target-players.en.png" caption="Settings > General with the target number of players per team enabled, one target field per position." %}

For how searches contact substitutes (favorites, delays, rating ranges), see [substitute search settings](/substitute-search-settings/).

## Team notifications

By default, league managers are notified about absences and substitutions. Each team's settings let you route these notifications to the **team captain only**: the captain is informed when a player of that team is absent, is replaced, or when no substitute was found, instead of the league manager. Managers can still choose to receive these notifications for the whole league in the **Notifications** tab of the league settings.

See [roles and access](/roles-and-access/) for what captains and managers can do.

## Related articles

* [Adding players](/adding-players/)
* [Substitutes overview](/substitutes-overview/)
* [Substitute search settings](/substitute-search-settings/)
* [Roles and access](/roles-and-access/)

Questions? Contact us at [info@league2go.com](mailto:info@league2go.com).
