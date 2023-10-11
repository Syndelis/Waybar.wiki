# waybar-battery(5)

2023-10-11



<a name="name"></a>

# Name


waybar - battery module


<a name="description"></a>

# Description


The **battery** module displays the current capacity and state (eg. charging) of your battery.


<a name="configuration"></a>

# Configuration


**bat**:   
	typeof: string   
	The battery to monitor, as in /sys/class/power_supply/ instead of auto detect.

**adapter**:   
	typeof: string   
	The adapter to monitor, as in /sys/class/power_supply/ instead of auto detect.

**full-at**:   
	typeof: integer   
	Define the max percentage of the battery, for when you've set the battery to stop charging at a lower level to save it. For example, if you've set the battery to stop at 80% that will become the new 100%.

**design-capacity**:   
	typeof: bool   
	default: false   
	Option to use the battery design capacity instead of it's current maximal capacity.

**interval**:   
	typeof: integer   
	default: 60   
	The interval in which the information gets polled.

**states**:   
	typeof: object   
	A number of battery states which get activated on certain capacity levels. See **waybar-states(5)**.

**format**:   
	typeof: string   
	default: {capacity}%   
	The format, how information should be displayed.

**format-time**:   
	typeof: string   
	default: {H} h {M} min   
	The format, how the time should be displayed.

**format-icons**:   
	typeof: array/object   
	Based on the current capacity, the corresponding icon gets selected.   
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

**bat-compatibility**:   
	typeof: bool   
	default: false   
	Option to enable battery compatibility if not detected.


<a name="format-replacements"></a>

# Format Replacements


**{capacity}**: Capacity in percentage

**{power}**: Power in watts

**{icon}**: Icon, as defined in **format-icons**.

**{time}**: Estimate of time until full or empty. Note that this is based on the power draw at the last refresh time, not an average.


<a name="time-format"></a>

# Time Format


The **battery** module allows you to define how time should be formatted via **format-time**.

The three arguments are:
**{H}**: Hours
**{M}**: Minutes
**{m}**: Zero-padded minutes


<a name="custom-formats"></a>

# Custom Formats


The **battery** module allows one to define custom formats based on up to two factors. The best fitting format will be selected.

**format-&lt;state&gt;**: With **states**, a custom format can be set depending on the capacity of your battery.

**format-&lt;status&gt;**: With the status, a custom format can be set depending on the status in /sys/class/power_supply/&lt;bat&gt;/status (in lowercase).

**format-&lt;status&gt;-&lt;state&gt;**: You can also set a custom format depending on both values.


<a name="states"></a>

# States


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
Every entry (**state**) consists of a **&lt;name&gt;** (typeof: **string**) and a **&lt;value&gt;** (typeof: **integer**).
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
The state can be addressed as a CSS class in the **style.css**. The name of the CSS class is the **&lt;name&gt;** of the state.	Each class gets activated when the current capacity is equal or below the configured **&lt;value&gt;**.
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
Also each state can have its own **format**. Those con be configured via **format-&lt;name&gt;**. Or if you want to differentiate a bit more even as **format-&lt;status&gt;-&lt;state&gt;**. For more information see **custom-formats**.





<a name="examples"></a>

# Examples


    .RS 4
    "battery": {
    	"bat": "BAT2",
    	"interval": 60,
    	"states": {
    		"warning": 30,
    		"critical": 15
    	},
    	"format": "{capacity}% {icon}",
    	"format-icons": ["", "", "", "", ""],
    	"max-length": 25
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#battery**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#battery.&lt;status&gt;**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**&lt;status&gt;** is the value of /sys/class/power_supply/&lt;bat&gt;/status in lowercase.
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#battery.&lt;state&gt;**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**&lt;state&gt;** can be defined in the **config**. For more information see **states**.
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#battery.&lt;status&gt;.&lt;state&gt;**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
Combination of both **&lt;status&gt;** and **&lt;state&gt;**.
