<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Chromatica Wiki</span></h1><p><span>Chromatica lets your players customize their in-game display name with solid colors, gradients, and text formatting through an in-game GUI.</span></p><h2><span>Pages</span></h2><ul><li><p><a href="https://github.com/mrkoszos/chromatica/wiki/Commands-and-permissions"><strong><span>Commands &amp; Permissions</span></strong></a><span> — every subcommand, alias, and permission node</span></p></li><li><p><a href="https://github.com/mrkoszos/chromatica/wiki/Configuration"><strong><span>Configuration</span></strong></a><span> — </span><code><span>config.yml</span></code><span> and </span><code><span>presets.yml</span></code><span> reference</span></p></li><li><p><a href="https://github.com/mrkoszos/chromatica/wiki/Integrations"><strong><span>Integrations</span></strong></a><span> — hooking Chromatica names into TAB and chat plugins</span></p></li><li><p><a href="https://github.com/mrkoszos/chromatica/wiki/FAQ"><strong><span>FAQ</span></strong></a><span> — common questions and troubleshooting</span></p></li></ul><h2><span>Quick Overview</span></h2>
  |  
-- | --
Main command | /chromatica (aliases: /chrome, /cf, /namecolor, /nc, /chromify)
Soft dependency | PlaceholderAPI (optional — enables %chromatica_name% and %chromatica_name_legacy%)
Storage | Per-player YAML files under plugins/Chromatica/playerdata/
Menus | Colors, Gradients, Formatting, Presets, Favorites

<h2><span>Feature Summary</span></h2><ul><li><p><span>🖌️ Solid colors via hex input (anvil GUI)</span></p></li><li><p><span>🌈 Multi-stop gradients</span></p></li><li><p><span>🔤 Bold / italic / underline / strikethrough</span></p></li><li><p><span>🎁 Configurable presets (</span><code><span>presets.yml</span></code><span>)</span></p></li><li><p><span>⭐ Up to 5 saved favorite styles per player</span></p></li><li><p><span>💬 Chat name rendering out of the box</span></p></li><li><p><span>🔌 PlaceholderAPI support for use in other plugins (tab lists, scoreboards, chat plugins)</span></p></li><li><p><span>🔊 Sound feedback on menu actions</span></p></li><li><p><span>⏱️ Configurable rate limit on style changes</span></p></li><li><p><span>🔎 </span><code><span>/chromatica view &lt;player&gt;</span></code><span> to inspect another player's style </span><em><span>(requires </span></em><code><em><span>chromatica.view</span></em></code><em><span>)</span></em></p></li></ul><blockquote><p><span>Some features on this page (sound effects, rate limit, </span><code><span>/chromatica view</span></code><span>) ship in the config format documented here; check your installed version's changelog if a setting doesn't appear yet.</span></p></blockquote></body></html><!--EndFragment-->
</body>
</html># Chromatica Wiki

Chromatica lets your players customize their in-game display name with solid colors, gradients, and text formatting through an in-game GUI.

## Pages

- **[[Commands & Permissions](https://github.com/mrkoszos/chromatica/wiki/Commands-and-permissions)](https://github.com/mrkoszos/chromatica/wiki/Commands-and-permissions)** — every subcommand, alias, and permission node
- **[[Configuration](https://github.com/mrkoszos/chromatica/wiki/Configuration)](https://github.com/mrkoszos/chromatica/wiki/Configuration)** — `config.yml` and `presets.yml` reference
- **[[Integrations](https://github.com/mrkoszos/chromatica/wiki/Integrations)](https://github.com/mrkoszos/chromatica/wiki/Integrations)** — hooking Chromatica names into TAB and chat plugins
- **[[FAQ](https://github.com/mrkoszos/chromatica/wiki/FAQ)](https://github.com/mrkoszos/chromatica/wiki/FAQ)** — common questions and troubleshooting

## Quick Overview

| | |
|---|---|
| **Main command** | `/chromatica` (aliases: `/chrome`, `/cf`, `/namecolor`, `/nc`, `/chromify`) |
| **Soft dependency** | PlaceholderAPI *(optional — enables `%chromatica_name%` and `%chromatica_name_legacy%`)* |
| **Storage** | Per-player YAML files under `plugins/Chromatica/playerdata/` |
| **Menus** | Colors, Gradients, Formatting, Presets, Favorites |

## Feature Summary

- 🖌️ Solid colors via hex input (anvil GUI)
- 🌈 Multi-stop gradients
- 🔤 Bold / italic / underline / strikethrough
- 🎁 Configurable presets (`presets.yml`)
- ⭐ Up to 5 saved favorite styles per player
- 💬 Chat name rendering out of the box
- 🔌 PlaceholderAPI support for use in other plugins (tab lists, scoreboards, chat plugins)
- 🔊 Sound feedback on menu actions
- ⏱️ Configurable rate limit on style changes
- 🔎 `/chromatica view <player>` to inspect another player's style *(requires `chromatica.view`)*

> Some features on this page (sound effects, rate limit, `/chromatica view`) ship in the config format documented here; check your installed version's changelog if a setting doesn't appear yet.