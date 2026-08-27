<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Chromatica Wiki</h1>
<p>Chromatica lets your players customize their in-game display name with solid colors, gradients, and text formatting through an in-game GUI.</p>
<h2>Pages</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Commands-and-Permissions.md">Commands &amp; Permissions</a></strong> — every subcommand, alias, and permission node</li>
<li><strong><a href="https://claude.ai/chat/Configuration.md">Configuration</a></strong> — <code>config.yml</code> and <code>presets.yml</code> reference</li>
<li><strong><a href="https://claude.ai/chat/Integrations.md">Integrations</a></strong> — hooking Chromatica names into TAB and chat plugins</li>
<li><strong><a href="https://claude.ai/chat/FAQ.md">FAQ</a></strong> — common questions and troubleshooting</li>
</ul>
<h2>Quick Overview</h2>

  |  
-- | --
Main command | /chromatica (aliases: /chrome, /cf, /namecolor, /nc, /chromify)
Soft dependency | PlaceholderAPI (optional — enables %chromatica_name% and %chromatica_name_legacy%)
Storage | Per-player YAML files under plugins/Chromatica/playerdata/
Menus | Colors, Gradients, Formatting, Presets, Favorites


<h2>Feature Summary</h2>
<ul>
<li>🖌️ Solid colors via hex input (anvil GUI)</li>
<li>🌈 Multi-stop gradients</li>
<li>🔤 Bold / italic / underline / strikethrough</li>
<li>🎁 Configurable presets (<code>presets.yml</code>)</li>
<li>⭐ Up to 5 saved favorite styles per player</li>
<li>💬 Chat name rendering out of the box</li>
<li>🔌 PlaceholderAPI support for use in other plugins (tab lists, scoreboards, chat plugins)</li>
<li>🔊 Sound feedback on menu actions</li>
<li>⏱️ Configurable rate limit on style changes</li>
<li>🔎 <code>/chromatica view &lt;player&gt;</code> to inspect another player's style <em>(requires <code>chromatica.view</code>)</em></li>
</ul>
<blockquote>
<p>Some features on this page (sound effects, rate limit, <code>/chromatica view</code>) ship in the config format documented here; check your installed version's changelog if a setting doesn't appear yet.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># Chromatica Wiki

Chromatica lets your players customize their in-game display name with solid colors, gradients, and text formatting through an in-game GUI.

## Pages

- **[[Commands & Permissions](https://claude.ai/chat/Commands-and-Permissions.md)](Commands-and-Permissions.md)** — every subcommand, alias, and permission node
- **[[Configuration](https://claude.ai/chat/Configuration.md)](Configuration.md)** — `config.yml` and `presets.yml` reference
- **[[Integrations](https://claude.ai/chat/Integrations.md)](Integrations.md)** — hooking Chromatica names into TAB and chat plugins
- **[[FAQ](https://claude.ai/chat/FAQ.md)](FAQ.md)** — common questions and troubleshooting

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