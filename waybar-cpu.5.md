# waybar-cpu(5)

2023-10-11



<a name="name"></a>

# Name


waybar - cpu module


<a name="description"></a>

# Description


The **cpu** module displays the current cpu utilization.


<a name="configuration"></a>

# Configuration


**interval**:   
	typeof: integer   
	default: 10   
	The interval in which the information gets polled.

**format**:   
	typeof: string    
	default: {usage}%   
	The format, how information should be displayed. On {} data gets inserted.

**format-icons**:   
	typeof: array/object   
	Based on the current usage, the corresponding icon gets selected.   
	The order is **low** to **high**. Or by the state if it is an object.

**max-length**:   
	typeof: integer   
	The maximum length in character the module should display.

**min-length**:   
	typeof: integer   
	The minimum length in characters the module should take up.

**align**:   
	typeof: float   
	The alignment of the text, where 0 is left-aligned and 1 is right-aligned. If the module is rotated, it will follow the flow of the text.

**rotate**:   
	typeof: integer   
	Positive value to rotate the text label.

**states**:   
	typeof: object   
	A number of cpu usage states which get activated on certain usage levels. See **waybar-states(5)**.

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

**tooltip**:   
	typeof: bool   
	default: true   
	Option to disable tooltip on hover.


<a name="format-replacements"></a>

# Format Replacements


**{load}**: Current cpu load.

**{usage}**: Current overall cpu usage.

**{usage**{n}**}**: Current cpu core n usage. Cores are numbered from zero, so first core will be {usage0} and 4th will be {usage3}.

**{avg\_frequency}**: Current cpu average frequency (based on all cores) in GHz.

**{max\_frequency}**: Current cpu max frequency (based on the core with the highest frequency) in GHz.

**{min\_frequency}**: Current cpu min frequency (based on the core with the lowest frequency) in GHz.

**{icon}**: Icon for overall cpu usage.

**{icon**{n}**}**: Icon for cpu core n usage. Use like {icon0}.


<a name="examples"></a>

# Examples


Basic configuration:

    .RS 4
    "cpu": {
    	"interval": 10,
    	"format": "{}% ",
    	"max-length": 10
    }

Cpu usage per core rendered as icons:

    .RS 4
    "cpu": {
    	"interval": 1,
    	"format": "{icon0}{icon1}{icon2}{icon3} {usage:>2}% ",
    	"format-icons": ["▁", "▂", "▃", "▄", "▅", "▆", "▇", "█"],
    },


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#cpu**
