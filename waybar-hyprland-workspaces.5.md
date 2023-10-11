# waybar-hyprland-workspaces(5)

2023-10-11



<a name="name"></a>

# Name


waybar - hyprland workspaces module


<a name="description"></a>

# Description


The **workspaces** module displays the currently used workspaces in hyprland compositor.


<a name="configuration"></a>

# Configuration


Addressed by **hyprland/workspaces**

**format**:   
	typeof: string   
	default: {id}   
	The format, how information should be displayed.

**format-icons**:   
	typeof: array   
	Based on the workspace id and state, the corresponding icon gets selected. See **icons**.

**window-rewrite**:   
	typeof: object   
	Regex rules to map window class to an icon or preferred method of representation for a workspace's window.
Keys are the rules, while the values are the methods of representation.

**window-rewrite-default**:
typeof: string   
	default: "?"   
	The default method of representation for a workspace's window. This will be used for windows whose classes do not match any of the rules in **window-rewrite**.

**format-window-separator**:   
	typeof: string   
	default: " "   
	The separator to be used between windows in a workspace.

**show-special**:   
	typeof: bool   
	default: false   
	If set to true, special workspaces will be shown.

**all-outputs**:   
	typeof: bool   
	default: false   
	If set to false workspaces group will be shown only in assigned output. Otherwise all workspace groups are shown.

**active-only**:   
	typeof: bool   
	default: false   
	If set to true, only the active workspace will be shown.

**sort-by**:   
	typeof: string   
	default: "default"   
	If set to number, workspaces will sort by number.
If set to name, workspaces will sort by name.
If set to id, workspaces will sort by id.
If none of those, workspaces will sort with default behavior.


<a name="format-replacements"></a>

# Format Replacements


**{id}**: id of workspace assigned by compositor

**{name}**: workspace name assigned by compositor

**{icon}**: Icon, as defined in **format-icons**.


<a name="icons"></a>

# Icons


Additional to workspace name matching, the following **format-icons** can be set.

.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**default**: Will be shown, when no string match is found and none of the below conditions have defined icons.
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**active**: Will be shown, when workspace is active
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**special**: Will be shown on non-active special workspaces
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**empty**: Will be shown on non-active, non-special empty persistent workspaces
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**visible**: Will be shown on workspaces that are visible but not active. For example: this is useful if you want your visible workspaces on other monitors to have the same look as active.
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**persistent**: Will be shown on non-empty persistent workspaces



<a name="examples"></a>

# Examples


    .RS 4
    "hyprland/workspaces": {
    	"format": "{name}: {icon}",
    	"format-icons": {
    		"1": "",
    		"2": "",
    		"3": "",
    		"4": "",
    		"5": "",
    		"active": "",
    		"default": ""
    	},
    	"persistent-workspaces": {
    		"*": 5, // 5 workspaces by default on every monitor
    		"HDMI-A-1": 3 // but only three on HDMI-A-1
    	}
    }

    .RS 4
    "hyprland/workspaces": {
    	"format": "{name}: {icon}",
    	"format-icons": {
    		"1": "",
    		"2": "",
    		"3": "",
    		"4": "",
    		"5": "",
    		"active": "",
    		"default": ""
    	},
    	"persistent-workspaces": {
    		"*": [ 2,3,4,5 ], // 2-5 on every monitor
    		"HDMI-A-1": [ 1 ] // but only workspace 1 on HDMI-A-1
    	}
    }

    .RS 4
    "hyprland/workspaces": {
    	"format": "{name}n{windows}",
    	"format-window-separator": "n",
    	"window-rewrite-default": "",
    	"window-rewrite": {
    		"firefox": "",
    		"foot": "",
    		"code": "󰨞",
    	}
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.active**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.empty**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.visible**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.persistent**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.special**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.urgent**
