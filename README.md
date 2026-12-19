<div align="center">
  <img src="assets/three-teams.png" alt="Red, blue, and green banners outside a mountain fortress" width="960">
  <h1>Fights by Sheeves</h1>
  <p><strong>Live WvW and PvE combat stats for Guild Wars 2</strong></p>
  <p>See who joined the fight, what each side did, and how your squad performed.</p>
  <p>
    <a href="https://github.com/SBP1213/Fights-By-Sheeves/releases/latest"><strong>Download the latest release</strong></a>
    &nbsp;·&nbsp; <a href="#install">Install</a>
    &nbsp;·&nbsp; <a href="#set-up-your-overlay">Setup tips</a>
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
    <td valign="top"><a href="assets/wvw-summary.png"><img src="assets/wvw-summary.png" alt="WvW fight summary with Squad, Off Squad and three color-coded teams, a combat timer, and stat icons" width="460"></a></td>
    <td valign="top"><a href="assets/wvw-specializations.png"><img src="assets/wvw-specializations.png" alt="Anonymous WvW team rows with profession and elite specialization icons" width="460"></a></td>
  </tr>
</table>

*Select either screenshot to view it at full size.*

## Install

1. Install **Nexus** and use **Nexus → Addons → Library** to install **ArcDPS**. Restart Guild Wars 2 to load ArcDPS. [Nexus installation guide](https://raidcore.gg/gw2/guides/tools/nexus/installation) · [Nexus ArcDPS setup](https://raidcore.gg/gw2/guides/tools/nexus/compatibility#arcdps-and-its-extensions)
2. Download the **Fights.by.Sheeves.dll** asset and place it in the `addons` folder inside your Guild Wars 2 installation. [Latest release](https://github.com/SBP1213/Fights-By-Sheeves/releases/latest)
3. Open **Nexus → Addons → Installed** and load **Fights by Sheeves**. The matching window opens in WvW or PvE. If you closed it manually, reopen it through the addon's **Configure** menu in Nexus.

Nexus checks GitHub for new versions after installation. You can also select **Check for Updates** in Nexus. If you still have the original `1.0.0` DLL, replace it manually once to switch to the GitHub updater. [Nexus update guide](https://raidcore.gg/gw2/guides/tools/nexus/installation#updating)

## Dependencies

| Addon | Status | What it provides |
| --- | --- | --- |
| [Nexus](https://raidcore.gg/gw2/nexus) | **Required** | Loads the overlay and manages updates. |
| [ArcDPS](https://www.deltaconnected.com/arcdps/) | **Required for combat capture** | Supplies live combat events. ArcDPS file logging is optional. |
| [ArcDPS Healing Stats](https://github.com/Krappa322/arcdps_healing_stats/releases/tag/v2.20.rc1) | **Optional** | Adds Healing, Barrier, Heal + Barrier, and their per-second columns for reporting squad members. **2.20rc1** is the verified build. |
| [ArcDPS Unofficial Extras](https://github.com/Krappa322/arcdps_unofficial_extras_releases/releases) | **Optional** | Enables graphics presets and keeps subgroup assignments current as players move between groups. ArcDPS supplies basic subgroup assignments on its own. |

For healing, open **Heal Stats Options** and enable **Share live stats** and **Log healing to EVTC logs**. The second option also publishes the events that the overlay reads live. ArcDPS WvW file logging can stay off. In Fights by Sheeves, right-click a header and enable the columns you want under **Visible columns → Healing & Barrier**. [Healing Stats setup](https://github.com/Krappa322/arcdps_healing_stats/blob/master/README.md)

## Set up your overlay

### Choose and arrange columns

1. Right-click a table header and open **Visible columns**. Start with **DPS**, **Damage Taken**, **Downs dealt**, **Kills**, **Strips**, and **Cleanses** for a compact WvW view. Hover a stat in the menu to see what it measures.
2. Click a header to sort. Drag headers to reorder them and drag the dividers to resize. Enable **Rank** under **Overview** to number player rows in the current sort order.
3. Open **Column appearance** to choose a name, symbol, or both for the header and to set header and row alignment. In WvW, use **Show advanced columns** for Analytics by Sheeves.

### Save and restore a layout

1. Arrange your columns, then size and position the window. From the header menu, open **Column configurations**, enter a name, and select **Save current**.
2. Pick a layout under **Apply configuration**. After changing the layout or moving the window, use **Update existing** to save over the same name.
3. To share a layout, open **Apply configuration → Copy share code** and select its name. To load a shared layout, copy its code and use **Apply configuration → Import from clipboard**.

Use **Settings → Lock window position** to anchor the overlay. WvW tabs share a layout, and PvE has its own.

### Use graphics presets

1. Set your graphics in Guild Wars 2. In either overlay, open **Graphics**, type a preset name, and select **Save current graphics**. Select the preset later under **Apply preset**.
2. In **Nexus → Fights by Sheeves → Configure**, enable **Auto-sync graphics by game mode** and assign presets for WvW and PvE. You can also assign a PvP preset. PvP uses the PvE preset until you choose one.
3. Select **Manage graphics presets** in the same Configure panel to save or apply presets in PvP or Heart of the Mists.

Graphics switching requires ArcDPS, Unofficial Extras, and a supported Guild Wars 2 build.

### Review fights

- In WvW, open **Settings** to choose when the fight ends. You can follow your combat state or the squad's and adjust the grace and inactivity timers. The latest results stay visible until the next fight starts.
- Open **History** to review one of the last 20 completed fights per mode while the add-on is loaded. **Back to live** returns to the current or most recent fight. WvW History opens on **Recorded snapshot** and can show a matching ArcDPS `.evtc` or `.zevtc` log.

## About live coverage

Live tracking works with ArcDPS logging off. WvW counts reflect players the addon observed participating in the fight. Coverage for off-squad allies and opponents depends on what ArcDPS exposes and on compatible game and addon builds. A dash means the data for that row or stat is unavailable.

If a game or ArcDPS update changes what is available, include the addon versions, game mode, and an anonymized screenshot when reporting it. [Report an issue](https://github.com/SBP1213/Fights-By-Sheeves/issues/new)

---

Made by [ScubaSheeves](https://www.twitch.tv/scubasheeves).
