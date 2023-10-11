# waybar-memory(5)

2023-10-11



<a name="name"></a>

# Name


waybar - memory module


<a name="description"></a>

# Description


The **memory** module displays the current memory utilization.


<a name="configuration"></a>

# Configuration


Addressed by **memory**

**interval**:   
	typeof: integer  
	default: 30   
	The interval in which the information gets polled.

**format**:   
	typeof: string   
	default: {percentage}%   
	The format, how information should be displayed.

**format-icons**:   
	typeof: array/object   
	Based on the current percentage, the corresponding icon gets selected.   
	The order is **low** to **high**. Or by the state if it is an object.

**rotate**:   
	typeof: integer   
	Positive value to rotate the text label.

**states**:   
	typeof: object   
	A number of memory utilization states which get activated on certain percentage thresholds. See **waybar-states(5)**.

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

**tooltip**:   
	typeof: bool   
	default: true   
	Option to disable tooltip on hover.


<a name="format-replacements"></a>

# Format Replacements


**{percentage}**: Percentage of memory in use.

**{swapPercentage}**: Percentage of swap in use.

**{total}**: Amount of total memory available in GiB.

**{swapTotal}**: Amount of total swap available in GiB.

**{used}**: Amount of used memory in GiB.

**{swapUsed}**: Amount of used swap in GiB.

**{avail}**: Amount of available memory in GiB.

**{swapAvail}**: Amount of available swap in GiB.


<a name="examples"></a>

# Examples


    .RS 4
    "memory": {
    	"interval": 30,
    	"format": "{}% ",
    	"max-length": 10
    }


<a name="formatted-memory-values"></a>

### FORMATTED MEMORY VALUES


    .RS 4
    "memory": {
    	"interval": 30,
    	"format": "{used:0.1f}G/{total:0.1f}G "
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#memory**
