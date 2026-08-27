<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Commands &amp; Permissions</h1>
<h2>Command</h2>
<p>Base command: <code>/chromatica</code>
Aliases: <code>/chrome</code>, <code>/cf</code>, <code>/namecolor</code>, <code>/nc</code>, <code>/chromify</code></p>
<p>Usage: <code>/chromatica [color|gradient|formatting|presets|favorites|view|reload|reset|set|clear]</code></p>

Subcommand | Description | Who | Permission
-- | -- | -- | --
(none) | Opens the main Chromatica menu | Players | chromatica.use
color / colors | Opens the solid color picker | Players | chromatica.use
gradient / gradients | Opens the gradient builder | Players | chromatica.use
formatting / format | Opens the text formatting menu (bold/italic/underline/strikethrough) | Players | chromatica.use
presets / preset | Opens the preset gallery | Players | chromatica.use
favorites / favourites / favs | Opens saved favorite styles (max 5 slots) | Players | chromatica.use
view <player> | Shows another player's current name style without changing it | Staff | chromatica.view
reload | Reloads presets.yml (and config.yml) from disk | Admin | chromatica.reload
reset <player> / clear <player> | Resets a player's style back to default | Admin | chromatica.reset
set <player> <preset> | Applies a preset to a player | Admin | chromatica.set


<h3>Example: giving a helper rank read-only access</h3>
<pre><code class="language-yaml"># LuckPerms example
/lp group helper permission set chromatica.view true
</code></pre>
<p>This lets helpers run <code>/chromatica view &lt;player&gt;</code> to check what a player's name currently looks like (useful for moderation) without granting them reset/set rights.</p></body></html><!--EndFragment-->
</body>
</html>