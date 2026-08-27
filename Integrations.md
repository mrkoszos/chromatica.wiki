<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Integrations</h1>
<p>Chromatica only touches two things directly: the player's <strong>chat name</strong> (via its own chat listener) and, if PlaceholderAPI is installed, two placeholders:</p>

Placeholder | Format | Use for
-- | -- | --
%chromatica_name% | MiniMessage | Plugins/configs that read MiniMessage (Paper-native, most modern chat/tab plugins)
%chromatica_name_legacy% | Legacy §-codes | Plugins that only understand old-style color codes


<p>Everywhere else (tab list, other chat formats, scoreboards) is handled by whatever tab/chat plugin you run, using these placeholders. Chromatica does <strong>not</strong> need to know about TAB or your chat plugin — the integration lives entirely in their configs.</p>
<hr>
<h2>Tab List — <a href="https://github.com/NEZNAMY/TAB">TAB</a></h2>
<p>TAB splits the display name into <code>tabprefix</code> / <code>customtabname</code> / <code>tabsuffix</code>, configured per group or per user, under the <code>tablist-name-formatting</code> section of <code>config.yml</code>.</p>
<p><strong><code>config.yml</code> (TAB):</strong></p>
<pre><code class="language-yaml">tablist-name-formatting:
  enabled: true
</code></pre>
<p><strong><code>groups.yml</code> (TAB) — apply to everyone by default:</strong></p>
<pre><code class="language-yaml">_DEFAULT_:
  customtabname: "%chromatica_name_legacy%"
</code></pre>
<p>Use <code>%chromatica_name_legacy%</code> here — TAB's tablist formatting predates MiniMessage support in most setups, so the legacy <code>§</code>-code placeholder is the safer default. If your TAB version's tablist renderer supports MiniMessage/hex directly, <code>%chromatica_name%</code> will look better (gradients render properly instead of being flattened to the nearest legacy color).</p>
<p>If <code>customtabname</code> is left undefined for a player, TAB falls back to their vanilla name — so this only needs to be set once, globally, via <code>_DEFAULT_</code>.</p>
<hr>
<h2>Chat — LuckPerms-driven / MiniMessage chat plugins</h2>
<p>If your chat plugin (LPC or similar) reads its format from a LuckPerms meta key and renders it with MiniMessage, drop the placeholder straight into the format string that plugin uses — replacing whatever placeholder it normally uses for the player's name:</p>
<pre><code>/lp group default meta set chat.format "&lt;prefix&gt; %chromatica_name%&lt;gray&gt;:&lt;/gray&gt; &lt;white&gt;&lt;message&gt;&lt;/white&gt;"
</code></pre>
<p><strong>Two things to check on whichever chat plugin you pick:</strong></p>
<ol>
<li>Does it resolve <strong>PlaceholderAPI</strong> placeholders inside the format string before or after MiniMessage parsing? If PAPI runs first, <code>%chromatica_name%</code> resolves to raw MiniMessage tags, which then get parsed correctly — this is the expected order for most chat plugins.</li>
<li>If it does <em>not</em> support PlaceholderAPI, only its own built-in name placeholder, use <code>%chromatica_name_legacy%</code> as a plugin variable/fallback instead, or disable Chromatica's own chat listener (see below) and let the chat plugin fully own the name portion of the message.</li>
</ol>
<h3>Avoiding double formatting</h3>
<p>Chromatica's built-in <code>ChromaticaChatListener</code> renders the player's styled name and prepends it to every chat message. If your chat plugin <em>also</em> inserts <code>%chromatica_name%</code> into its own format, you'll get the name twice.</p>
<p>Pick one:</p>
<ul>
<li><strong>Let the chat plugin own it:</strong> set <code>settings.chat-listener.enabled: false</code> in Chromatica's <code>config.yml</code> (see <a href="https://claude.ai/chat/Configuration.md">Configuration</a>) and rely solely on the placeholder inside the chat plugin's format.</li>
<li><strong>Let Chromatica own it:</strong> don't reference <code>%chromatica_name%</code> in the chat plugin's format at all, and let <code>ChromaticaChatListener</code> handle the name portion — configure the chat plugin's format to only affect the message body.</li>
</ul>
<p>Running both without disabling one of them is the most common integration mistake — if you see a player's colored name twice in chat, this is why.</p></body></html><!--EndFragment-->
</body>
</html># Integrations

Chromatica only touches two things directly: the player's **chat name** (via its own chat listener) and, if PlaceholderAPI is installed, two placeholders:

| Placeholder | Format | Use for |
|---|---|---|
| `%chromatica_name%` | MiniMessage | Plugins/configs that read MiniMessage (Paper-native, most modern chat/tab plugins) |
| `%chromatica_name_legacy%` | Legacy `§`-codes | Plugins that only understand old-style color codes |

Everywhere else (tab list, other chat formats, scoreboards) is handled by whatever tab/chat plugin you run, using these placeholders. Chromatica does **not** need to know about TAB or your chat plugin — the integration lives entirely in their configs.

---

## Tab List — [[TAB](https://github.com/NEZNAMY/TAB)](https://github.com/NEZNAMY/TAB)

TAB splits the display name into `tabprefix` / `customtabname` / `tabsuffix`, configured per group or per user, under the `tablist-name-formatting` section of `config.yml`.

**`config.yml` (TAB):**
```yaml
tablist-name-formatting:
  enabled: true
```

**`groups.yml` (TAB) — apply to everyone by default:**
```yaml
_DEFAULT_:
  customtabname: "%chromatica_name_legacy%"
```

Use `%chromatica_name_legacy%` here — TAB's tablist formatting predates MiniMessage support in most setups, so the legacy `§`-code placeholder is the safer default. If your TAB version's tablist renderer supports MiniMessage/hex directly, `%chromatica_name%` will look better (gradients render properly instead of being flattened to the nearest legacy color).

If `customtabname` is left undefined for a player, TAB falls back to their vanilla name — so this only needs to be set once, globally, via `_DEFAULT_`.

---

## Chat — LuckPerms-driven / MiniMessage chat plugins

If your chat plugin (LPC or similar) reads its format from a LuckPerms meta key and renders it with MiniMessage, drop the placeholder straight into the format string that plugin uses — replacing whatever placeholder it normally uses for the player's name:

```
/lp group default meta set chat.format "<prefix> %chromatica_name%<gray>:</gray> <white><message></white>"
```

**Two things to check on whichever chat plugin you pick:**
1. Does it resolve **PlaceholderAPI** placeholders inside the format string before or after MiniMessage parsing? If PAPI runs first, `%chromatica_name%` resolves to raw MiniMessage tags, which then get parsed correctly — this is the expected order for most chat plugins.
2. If it does *not* support PlaceholderAPI, only its own built-in name placeholder, use `%chromatica_name_legacy%` as a plugin variable/fallback instead, or disable Chromatica's own chat listener (see below) and let the chat plugin fully own the name portion of the message.

### Avoiding double formatting

Chromatica's built-in `ChromaticaChatListener` renders the player's styled name and prepends it to every chat message. If your chat plugin *also* inserts `%chromatica_name%` into its own format, you'll get the name twice.

Pick one:
- **Let the chat plugin own it:** set `settings.chat-listener.enabled: false` in Chromatica's `config.yml` (see [[Configuration](https://claude.ai/chat/Configuration.md)](Configuration.md)) and rely solely on the placeholder inside the chat plugin's format.
- **Let Chromatica own it:** don't reference `%chromatica_name%` in the chat plugin's format at all, and let `ChromaticaChatListener` handle the name portion — configure the chat plugin's format to only affect the message body.

Running both without disabling one of them is the most common integration mistake — if you see a player's colored name twice in chat, this is why.