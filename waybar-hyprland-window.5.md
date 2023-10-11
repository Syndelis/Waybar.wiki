# waybar-hyprland-window(5)

2023-10-11



<a name="name"></a>

# Name


waybar - hyprland window module


<a name="description"></a>

# Description


The **window** module displays the title of the currently focused window in Hyprland.


<a name="configuration"></a>

# Configuration


Addressed by **hyprland/window**

**format**:   
	typeof: string   
	default: {title}   
	The format, how information should be displayed. On {} the current window title is displayed.

**rewrite**:   
	typeof: object   
	Rules to rewrite window title. See **rewrite rules**.

**separate-outputs**:   
	typeof: bool   
	Show the active window of the monitor the bar belongs to, instead of the focused window.

**icon**:   
	typeof: bool   
	default: false   
	Option to hide the application icon.

**icon-size**:   
	typeof: integer   
	default: 24   
	Option to change the size of the application icon.


<a name="format-replacements"></a>

# Format Replacements

See the output of "hyprctl clients" for examples

**{title}**: The current title of the focused window.

**{initialTitle}**: The initial title of the focused window.

**{class}**: The current class of the focused window.

**{initialClass}**: The initial class of the focused window.


<a name="rewrite-rules"></a>

# Rewrite Rules


**rewrite** is an object where keys are regular expressions and values are
rewrite rules if the expression matches. Rules may contain references to
captures of the expression.

Regular expression and replacement follow ECMA-script rules.

If no expression matches, the title is left unchanged.

Invalid expressions (e.g., mismatched parentheses) are skipped.


<a name="examples"></a>

# Examples


    .RS 4
    "hyprland/window": {
    	"format": "{}",
    	"rewrite": {
    		"(.*) - Mozilla Firefox": "🌎 $1",
    		"(.*) - zsh": "> [$1]"
    	}
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#window**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**window#waybar.empty #window** When no windows are in the workspace


The following classes are applied to the entire Waybar rather than just the
window widget:

.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**window#waybar.empty** When no windows are in the workspace
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**window#waybar.solo** When one tiled window is visible in the workspace
(floating windows may be present)
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**window#waybar.&lt;app\_id&gt;** Where **&lt;app\_id&gt;** is the **class** (e.g. **chromium**) of
the solo tiled window in the workspace (use **hyprctl clients** to see classes)
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**window#waybar.floating** When there are only floating windows in the workspace
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**window#waybar.fullscreen** When there is a fullscreen window in the workspace;
useful with Hyprland's **fullscreen, 1** mode
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**window#waybar.swallowing** When there is a swallowed window in the workspace
