# FAQ / Troubleshooting

**I set a color/gradient but it doesn't show up in another plugin (tab list, scoreboard, etc.).**
That plugin needs PlaceholderAPI installed, and its config needs to reference `%chromatica_name%` (or `%chromatica_name_legacy%` for older/legacy-only plugins). Chromatica itself never writes to tab lists or scoreboards directly — see [[Integrations](https://claude.ai/chat/Integrations.md)](Integrations.md).

**A player's styled name shows up twice in chat.**
Both Chromatica's built-in chat listener and your chat plugin are rendering the name. Disable one — see the "Avoiding double formatting" section on [[Integrations](https://claude.ai/chat/Integrations.md)](Integrations.md).

**Changing my style does nothing / says to wait.**
The rate limit is on. Check `settings.rate-limit.seconds` in `config.yml`. Admins using `/chromatica set` or `/chromatica reset` always bypass it.

**I don't hear any sounds when using the menus.**
Check `settings.sound-effects.enabled` in `config.yml`, and confirm the sound names under `settings.sound-effects.sounds` are valid Bukkit `Sound` enum values for your server version — an invalid name silently disables that specific sound.

**My preset isn't showing up / uses the wrong icon.**
Check `presets.yml` — an unknown `material` value falls back to `NETHER_STAR` and logs a warning on `/chromatica reload`. A preset with an empty `colors` list is skipped entirely.

**Do favorites persist across restarts?**
Favorites are tied to your current session data alongside your active style. If you're on an older build and notice favorites reset after a restart, check your version's changelog — persistence for favorites is enforced starting from the release that ships `playerdata`-backed favorite storage.

**Can I let only certain ranks use certain presets/colors?**
Not yet — every preset and color is available to anyone with `chromatica.use`. If you need tier-restricted styles, track the plugin's releases/issue tracker for permission-gated presets.

**Where do I report bugs or request features?**
Join the [[Discord server](https://discord.gg/PjucdG2ESs)](https://discord.gg/PjucdG2ESs).