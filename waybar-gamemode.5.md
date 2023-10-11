# waybar-gamemode(5)

2023-10-11



<a name="name"></a>

# Name


waybar - gamemode module


<a name="description"></a>

# Description


The **gamemode** module displays if any game or application is running with   
Feral Gamemode optimizations.


<a name="configuration"></a>

# Configuration


**format**:   
	typeof: string   
	default: {glyph}   
	The text format.

**format-alt**:   
	typeof: string   
	default: {glyph} {count}   
	The text format when toggled.

**tooltip**:   
	typeof: bool   
	default: true   
	Option to disable tooltip on hover.

**tooltip-format**:   
	typeof: string   
	default: Games running: {glyph}   
	The text format of the tooltip.

**hide-not-running**:   
	typeof: bool   
	default: true   
	Defines if the module should be hidden if no games are running.

**use-icon**:   
	typeof: bool   
	default: true   
	Defines if the module should display a GTK icon instead of the specified **glyph**

**glyph**:   
	typeof: string   
	default:    
	The string icon to display. Only visible if **use-icon** is set to false.

**icon-name**:   
	typeof: string   
	default: input-gaming-symbolic   
	The GTK icon to display. Only visible if **use-icon** is set to true.

**icon-size**:   
	typeof: unsigned integer   
	default: 20   
	Defines the size of the icons.

**icon-spacing**:   
	typeof: unsigned integer   
	default: 4   
	Defines the spacing between the icon and the text.


<a name="format-replacements"></a>

# Format Replacements


**{glyph}**: The string icon glyph to use instead.

**{count}**: The amount of games running with gamemode optimizations.


<a name="tooltip-format-replacements"></a>

# Tooltip Format Replacements


**{count}**: The amount of games running with gamemode optimizations.


<a name="examples"></a>

# Examples


    .RS 4
    "gamemode": {
    	"format": "{glyph}",
    	"format-alt": "{glyph} {count}",
    	"glyph": "",
    	"hide-not-running": true,
    	"use-icon": true,
    	"icon-name": "input-gaming-symbolic",
    	"icon-spacing": 4,
    	"icon-size": 20,
    	"tooltip": true,
    	"tooltip-format": "Games running: {count}"
    }
    


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#gamemode**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#gamemode.running**
