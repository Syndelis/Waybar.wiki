# waybar-tray(5)

2023-10-11



<a name="name"></a>

# Name


waybar - tray module


<a name="description"></a>

# Description


_WARNING_ **tray** is still in beta. There may be bugs. Breaking changes may occur.


<a name="configuration"></a>

# Configuration


Addressed by **tray**

**icon-size**:   
	typeof: integer   
	Defines the size of the tray icons.

**show-passive-items**:   
	typeof: bool   
	default: false   
	Defines visibility of the tray icons with **Passive** status.

**smooth-scrolling-threshold**:   
	typeof: double   
	Threshold to be used when scrolling.

**spacing**:   
	typeof: integer   
	Defines the spacing between the tray icons.

**reverse-direction**:   
	typeof: bool   
	Defines if new app icons should be added in a reverse order

**on-update**:   
	typeof: string   
	Command to execute when the module is updated.


<a name="examples"></a>

# Examples


    .RS 4
    "tray": {
    	"icon-size": 21,
    	"spacing": 10
    }
    


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#tray**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#tray &gt; .passive**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#tray &gt; .active**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#tray &gt; .needs-attention**
