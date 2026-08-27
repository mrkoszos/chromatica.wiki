# Configuration

Chromatica ships two config files: `config.yml` (plugin behavior) and `presets.yml` (the preset gallery).

## `config.yml`

```yaml
# Chromatica configuration

settings:

  # Cooldown applied to changing a name style (color/gradient/formatting/preset).
  # Prevents spam-clicking through the GUI or command.
  rate-limit:
    enabled: true
    seconds: 5
    # Message sent when a player hits the cooldown. Supports '&' color codes.
    message: "&cPlease wait %seconds% seconds before changing your style again."

  # Sound feedback for GUI interactions.
  sound-effects:
    enabled: true
    volume: 1.0
    pitch: 1.0
    sounds:
      click: UI_BUTTON_CLICK          # Played when opening a menu / selecting an option
      save: ENTITY_EXPERIENCE_ORB_PICKUP  # Played when a style change is saved
      error: ENTITY_VILLAGER_NO        # Played on invalid input (e.g. bad hex code) or permission denial

  # Whether /chromatica view shows the target's name in chat, or opens a
  # read-only preview GUI instead.
  view:
    mode: chat   # chat | gui

  # Chromatica's own chat renderer (styled name prepended to chat messages).
  # Turn this off if a separate chat plugin (e.g. an LPC/MiniMessage-based
  # one) already inserts %chromatica_name% into its own format, to avoid
  # showing the styled name twice. See the Integrations page.
  chat-listener:
    enabled: true
```

**Notes:**
- `sounds.*` values must be valid [Bukkit `Sound` enum names](https://jd.papermc.io/paper/1.20/org/bukkit/Sound.html). An invalid name falls back to no sound and logs a warning, the same way `presets.yml` falls back to `NETHER_STAR` for an unknown material.
- Setting `sound-effects.enabled: false` disables all SFX without touching the per-sound keys, so you can flip it back on later without re-entering them.
- `rate-limit.enabled: false` removes the cooldown entirely — admin `set`/`reset` calls always bypass the rate limit regardless of this setting.

## `presets.yml`

```yaml
presets:
  sunset:
    display: "Sunset"
    material: BLAZE_POWDER
    colors: ["#FF512F", "#DD2476"]
  gold:
    display: "Gold"
    material: GOLD_INGOT
    colors: ["#FFD700"]
```

- `colors` with **one** entry → a solid color preset.
- `colors` with **two or more** entries → a gradient preset (rendered across all stops in order).
- `material` is the icon shown in the Presets menu; any valid `Material` name works, and unknown/misspelled materials silently fall back to `NETHER_STAR` with a console warning.
- `display` is the name shown in the GUI and in confirmation messages (e.g. *"Set Notch's style to preset 'Sunset'."*).

After editing either file, run `/chromatica reload` (`chromatica.reload`) to apply changes without restarting the server.