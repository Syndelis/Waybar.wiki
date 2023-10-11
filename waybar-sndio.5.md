# waybar-sndio(5)

2023-10-11



<a name="name"></a>

# Name


waybar - sndio module


<a name="description"></a>

# Description


The **sndio** module displays the current volume reported by sndio(7).

Additionally, you can control the volume by scrolling **up** or **down** while the
cursor is over the module, and clicking on the module toggles mute.


<a name="configuration"></a>

# Configuration


**format**:   
	typeof: string    
	default: {volume}%   
	The format for how information should be displayed.

**rotate**:   
	typeof: integer   
	Positive value to rotate the text label.

**max-length**:   
	typeof: integer   
	The maximum length in character the module should display.

**min-length**:   
	typeof: integer   
	The minimum length in characters the module should take up.

**align**:   
	typeof: float   
	The alignment of the text, where 0 is left-aligned and 1 is right-aligned. If the module is rotated, it will follow the flow of the text.

**scroll-step**:   
	typeof: int   
	default: 5   
	The speed in which to change the volume when scrolling.

**on-click**:   
	typeof: string   
	Command to execute when clicked on the module.
This replaces the default behaviour of toggling mute.

**on-click-middle**:   
	typeof: string   
	Command to execute when middle-clicked on the module using mousewheel.

**on-click-right**:   
	typeof: string   
	Command to execute when you right clicked on the module.

**on-update**:   
	typeof: string   
	Command to execute when the module is updated.

**on-scroll-up**:   
	typeof: string   
	Command to execute when scrolling up on the module.   
	This replaces the default behaviour of volume control.

**on-scroll-down**:   
	typeof: string   
	Command to execute when scrolling down on the module.   
	This replaces the default behaviour of volume control.

**smooth-scrolling-threshold**:   
	typeof: double   
	Threshold to be used when scrolling.


<a name="format-replacements"></a>

# Format Replacements


**{volume}**: Volume in percentage.

**{raw\_value}**: Volume as value reported by sndio.


<a name="examples"></a>

# Examples


    .RS 4
    "sndio": {
    	"format": "{raw_value} 🎜",
    	"scroll-step": 3
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#sndio**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#sndio.muted**
