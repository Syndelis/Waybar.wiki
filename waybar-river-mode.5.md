# waybar-river-mode(5)

2023-10-11



<a name="name"></a>

# Name


waybar - river mode module


<a name="description"></a>

# Description


The **mode** module displays the current mapping mode of river.


<a name="configuration"></a>

# Configuration


Addressed by **river/mode**

**format**:   
	typeof: string    
	default: {}   
	The format, how information should be displayed. On {} data gets inserted.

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

**on-click**:   
	typeof: string   
	Command to execute when clicked on the module.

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

**on-scroll-down**:   
	typeof: string   
	Command to execute when scrolling down on the module.

**smooth-scrolling-threshold**:   
	typeof: double   
	Threshold to be used when scrolling.


<a name="examples"></a>

# Examples


    .RS 4
    "river/mode": {
    	"format": " {}"
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#mode**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#mode.&lt;mode&gt;**
