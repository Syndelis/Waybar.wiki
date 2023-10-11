# waybar-sway-scratchpad(5)

2023-10-11



<a name="name"></a>

# Name


waybar - sway scratchpad module


<a name="description"></a>

# Description


The **scratchpad** module displays the scratchpad status in Sway


<a name="configuration"></a>

# Configuration


Addressed by **sway/scratchpad**

**format**:   
	typeof: string   
	default: {icon} {count}   
	The format, how information should be displayed.

**show-empty**:   
	typeof: bool   
	default: false   
	Option to show module when scratchpad is empty.

**format-icons**:   
	typeof: array/object   
	Based on the current scratchpad window counts, the corresponding icon gets selected.

**tooltip**:   
	typeof: bool   
	default: true   
	Option to disable tooltip on hover.

**tooltip-format**:   
	typeof: string   
	default: {app}: {title}   
	The format, how information in the tooltip should be displayed.


<a name="format-replacements"></a>

# Format Replacements


**{icon}**: Icon, as defined in **format-icons**.

**{count}**: Number of windows in the scratchpad.

**{app}**: Name of the application in the scratchpad.

**{title}**: Title of the application in the scratchpad.


<a name="examples"></a>

# Examples


    .RS 4
    "sway/scratchpad": {
    	"format": "{icon} {count}",
    	"show-empty": false,
    	"format-icons": ["", ""],
    	"tooltip": true,
    	"tooltip-format": "{app}: {title}"
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#scratchpad**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#scratchpad.empty**
