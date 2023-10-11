# waybar-states(5)

2023-10-11



<a name="name"></a>

# Name


waybar - states property


<a name="overview"></a>

# Overview


Some modules support 'states' which allows percentage values to be used as styling triggers to
apply a class when the value matches the declared state value.


<a name="states"></a>

# States


Every entry (**state**) consists of a **&lt;name&gt;** (typeof: **string**) and a **&lt;value&gt;** (typeof: **integer**).

.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
The state can be addressed as a CSS class in the **style.css**. The name of the CSS class is the **&lt;name&gt;** of the state.
Each class gets activated when the current value is equal to or less than the configured **&lt;value&gt;** for the **battery** module, or equal to or greater than the configured **&lt;value&gt;** for all other modules.


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
Also, each state can have its own **format**.
Those can be configured via **format-&lt;name&gt;**, or if you want to differentiate a bit more, as **format-&lt;status&gt;-&lt;state&gt;**.



<a name="example"></a>

# Example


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


<a name="styling-states"></a>

# Styling States


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#battery.&lt;state&gt;**
- **&lt;state&gt;** can be defined in the **config**.



<a name="example"></a>

# Example:


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#battery.warning: { background: orange; }**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#battery.critical: { background: red; }**
