<div align="center">
  <img src="assets/three-teams.png" alt="Red, blue, and green banners outside a mountain fortress" width="960">
  <h1>Fights by Sheeves</h1>
  <p><strong>Live WvW and PvE combat stats for Guild Wars 2</strong></p>
  <p>See who joined the fight, what each side did, and how your squad performed.</p>
  <p>
    <a href="https://github.com/SBP1213/ScubaSheevesWvWAddons/releases/latest"><strong>Download the latest release</strong></a>
    &nbsp;·&nbsp; <a href="#install">Install</a>
    &nbsp;·&nbsp; <a href="#dependencies">Dependencies</a>
    &nbsp;·&nbsp; <a href="#screenshots">Screenshots</a>
  </p>
</div>

## What you can track

| WvW | PvE |
| --- | --- |
| **Six views at a glance.** Compare Squad, Off Squad, Your Team, and both opponents in Summary or open a dedicated tab for each side. Teams are labeled red, blue, or green as their colors are identified. | **A dedicated party and squad window.** See player stats, subgroup numbers, and optional party totals with independent fight timing and settings. |
| **Who took part.** See observed player counts, profession and elite specialization breakdowns, and anonymous opponent rows. | **See who led each stat.** Sort by damage, DPS, boons, crowd control, or any available column. Add healing and barrier when Healing Stats is connected. |
| **Fight stats and review.** Track damage, damage taken, downs, kills, down contribution, strips, and cleanses. Review completed fights by map and start time. | **Track and review your encounters.** Capture starts in combat. Switch between History and Live without interrupting capture. |

## Screenshots

<table>
  <tr>
    <th width="50%">WvW Summary</th>
    <th width="50%">Opponent specializations</th>
  </tr>
  <tr>
    <td valign="top"><a href="assets/wvw-summary.png"><img src="assets/wvw-summary.png" alt="WvW Summary with squad, off-squad, and three team tabs and a combat timer" width="460"></a></td>
    <td valign="top"><a href="assets/wvw-specializations.png"><img src="assets/wvw-specializations.png" alt="Anonymous WvW team rows with profession and elite specialization icons" width="460"></a></td>
  </tr>
</table>

*These beta screenshots show the overlay layout. Select either image to view it at full size.*

## Install

1. Install **Nexus** and use **Nexus → Addons → Library** to install **ArcDPS**. Restart Guild Wars 2 to load ArcDPS. [Nexus installation guide](https://raidcore.gg/gw2/guides/tools/nexus/installation) · [Nexus ArcDPS setup](https://raidcore.gg/gw2/guides/tools/nexus/compatibility#arcdps-and-its-extensions)
2. Download the **Fights.by.Sheeves.dll** asset and place it in the `addons` folder inside your Guild Wars 2 installation. [Latest release](https://github.com/SBP1213/ScubaSheevesWvWAddons/releases/latest)
3. Open **Nexus → Addons → Installed** and load **Fights by Sheeves**. The matching window opens in WvW or PvE. If you closed it manually, reopen it through the addon's **Configure** menu in Nexus.

Nexus checks GitHub for new versions after installation. You can also select **Check for Updates** in Nexus. If you still have the original `1.0.0` DLL, replace it manually once to switch to the GitHub updater. [Nexus update guide](https://raidcore.gg/gw2/guides/tools/nexus/installation#updating)

## Dependencies

| Addon | Status | What it provides |
| --- | --- | --- |
| [Nexus](https://raidcore.gg/gw2/nexus) | **Required** | Loads the overlay and manages updates. |
| [ArcDPS](https://www.deltaconnected.com/arcdps/) | **Required for combat capture** | Supplies live combat events. ArcDPS file logging is optional. |
| [ArcDPS Healing Stats](https://github.com/Krappa322/arcdps_healing_stats/releases/tag/v2.20.rc1) | **Optional** | Adds Healing, Barrier, Heal + Barrier, and their per-second columns for reporting squad members. **2.20rc1** is the verified build. |
| [ArcDPS Unofficial Extras](https://github.com/Krappa322/arcdps_unofficial_extras_releases/releases) | **Optional** | Keeps subgroup assignments current as players move between groups, even between combat events. ArcDPS supplies basic subgroup assignments on its own. |

For healing, open **Heal Stats Options** and enable **Share live stats** and **Log healing to EVTC logs**. The second option also publishes the events that the overlay reads live. ArcDPS WvW file logging can stay off. In Fights by Sheeves, right-click a header and enable the columns you want under **Visible columns → Healing & Barrier**. [Healing Stats setup](https://github.com/Krappa322/arcdps_healing_stats/blob/master/README.md)

## Set up your overlay

- **Make the table yours.** Right-click a header to browse stat categories and hover a column for its description. Sort, reorder, and resize columns. Choose names, symbols, or both and set header and row alignment.
- **Save layouts.** Save named configurations with column choices, widths, order, window size, and position. Use **Update existing** to keep changes under the same name. WvW tabs share a layout, and PvE has its own. Each window can be locked in place.
- **Choose when a fight ends.** WvW can follow your combat state or the squad's, with adjustable grace and inactivity timers. After a fight ends, the latest results stay visible until the next fight starts.
- **Review a fight.** Each mode keeps the last 20 completed fights while the addon stays loaded. WvW History can compare a live snapshot with a matching ArcDPS `.evtc` or `.zevtc` log when available.

## About live coverage

Live tracking works with ArcDPS logging off. WvW counts reflect players the addon observed participating in the fight. Coverage for off-squad allies and opponents depends on what ArcDPS exposes and on compatible game and addon builds. A dash means the data for that row or stat is unavailable.

If a game or ArcDPS update changes what is available, include the addon versions, game mode, and an anonymized screenshot when reporting it. [Report an issue](https://github.com/SBP1213/ScubaSheevesWvWAddons/issues/new)

---

Made by [ScubaSheeves](https://www.twitch.tv/scubasheeves).
