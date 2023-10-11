# waybar-sway-workspaces(5)

2023-10-11



<a name="name"></a>

# Name


waybar - sway workspaces module


<a name="description"></a>

# Description


The **workspaces** module displays the currently used workspaces in Sway.


<a name="configuration"></a>

# Configuration


Addressed by **sway/workspaces**

**all-outputs**:   
	typeof: bool   
	default: false   
	If set to false, workspaces will only be shown on the output they are on. If set to true all workspaces will be shown on every output.

**format**:   
	typeof: string   
	default: {value}   
	The format, how information should be displayed.

**format-icons**:   
	typeof: array   
	Based on the workspace name and state, the corresponding icon gets selected. See **icons**.

**disable-scroll**:   
	typeof: bool   
	default: false   
	If set to false, you can scroll to cycle through workspaces. If set to true this behaviour is disabled.

**disable-click**:   
	typeof: bool   
	default: false   
	If set to false, you can click to change workspace. If set to true this behaviour is disabled.

**smooth-scrolling-threshold**:   
	typeof: double   
	Threshold to be used when scrolling.

**disable-scroll-wraparound**:   
	typeof: bool   
	default: false   
	If set to false, scrolling on the workspace indicator will wrap around to the first workspace when reading the end, and vice versa. If set to true this behavior is disabled.

**enable-bar-scroll**:   
	typeof: bool   
	default: false   
	If set to false, you can't scroll to cycle throughout workspaces from the entire bar. If set to true this behaviour is enabled.

**disable-markup**:   
	typeof: bool   
	default: false   
	If set to true, button label will escape pango markup.

**current-only**:   
	typeof: bool   
	default: false   
	If set to true. Only focused workspaces will be shown.

**persistent-workspaces**:   
	typeof: json (see below)   
	default: empty   
	Lists workspaces that should always be shown, even when non existent

**on-update**:   
	typeof: string   
	Command to execute when the module is updated.

**disable-auto-back-and-forth**:   
	typeof: bool   
	Whether to disable **workspace\_auto\_back\_and\_forth** when clicking on workspaces. If this is set to **true**, clicking on a workspace you are already on won't do anything, even if **workspace\_auto\_back\_and\_forth** is enabled in the Sway configuration.

**alphabetical\_sort**:   
	typeof: bool   
	Whether to sort workspaces alphabetically. Please note this can make "swaymsg workspace prev/next" move to workspaces inconsistent with the ordering shown in Waybar.

warp-on-scroll:   
	typeof: bool   
	default: true   
	If set to false, you can scroll to cycle through workspaces without mouse warping being enabled. If set to true this behaviour is disabled.


<a name="format-replacements"></a>

# Format Replacements


**{value}**: Name of the workspace, as defined by sway.

**{name}**: Number stripped from workspace value.

**{icon}**: Icon, as defined in **format-icons**.

**{index}**: Index of the workspace.

**{output}**: Output where the workspace is located.


<a name="icons"></a>

# Icons


Additional to workspace name matching, the following **format-icons** can be set.

.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**default**: Will be shown, when no string matches is found.
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**urgent**: Will be shown, when workspace is flagged as urgent
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**focused**: Will be shown, when workspace is focused
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**persistent**: Will be shown, when workspace is persistent one.
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**high-priority-named**: Icons by names will be shown always for that workspaces, independent by state.



<a name="persistent-workspaces"></a>

# Persistent Workspaces


Each entry of **persistent\_workspace** names a workspace that should always be shown.
Associated with that value is a list of outputs indicating **where** the workspace should be shown,
an empty list denoting all outputs.

    .RS 4
    "sway/workspaces": {
    	"persistent-workspaces": {
    		"3": [], // Always show a workspace with name '3', on all outputs if it does not exists
    		"4": ["eDP-1"], // Always show a workspace with name '4', on output 'eDP-1' if it does not exists
    		"5": ["eDP-1", "DP-2"] // Always show a workspace with name '5', on outputs 'eDP-1' and 'DP-2' if it does not exists
    	}
    }

n.b.: the list of outputs can be obtained from command line using **swaymsg -t get\_outputs**


<a name="examples"></a>

# Examples


    .RS 4
    "sway/workspaces": {
    	"disable-scroll": true,
    	"all-outputs": true,
    	"format": "{name}: {icon}",
    	"format-icons": {
    		"1": "",
    		"2": "",
    		"3": "",
    		"4": "",
    		"5": "",
    		"high-priority-named": [ "1", "2" ],
    		"urgent": "",
    		"focused": "",
    		"default": ""
    	}
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.visible**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.focused**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.urgent**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.persistent**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button.current\_output**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#workspaces button#sway-workspace-${name}**
