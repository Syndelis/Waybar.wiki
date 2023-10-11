# waybar-river-tags(5)

2023-10-11



<a name="name"></a>

# Name


waybar - river tags module


<a name="description"></a>

# Description


The **tags** module displays the current state of tags in river.


<a name="configuration"></a>

# Configuration


Addressed by **river/tags**

**num-tags**:   
	typeof: uint   
	default: 9   
	The number of tags that should be displayed. Max 32.

**tag-labels**:   
	typeof: array   
	The label to display for each tag.

**disable-click**:   
	typeof: bool   
	default: false   
	If set to false, you can left click to set focused tag. Right click to toggle tag focus. If set to true this behaviour is disabled.


<a name="example"></a>

# Example


    .RS 4
    "river/tags": {
    	"num-tags": 5
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#tags button**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#tags button.occupied**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#tags button.focused**
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#tags button.urgent**


Note that occupied/focused/urgent status may overlap. That is, a tag may be
both occupied and focused at the same time.


<a name="see-also"></a>

# See Also


waybar(5), river(1)
