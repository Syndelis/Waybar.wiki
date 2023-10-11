# waybar-sway-language(5)

2023-10-11



<a name="name"></a>

# Name


waybar - sway language module


<a name="description"></a>

# Description


The **language** module displays the current keyboard layout in Sway


<a name="configuration"></a>

# Configuration


Addressed by **sway/language**

**format**:   
	typeof: string   
	default: {}   
	The format, how layout should be displayed.

**tooltip-format**:   
	typeof: string   
	default: {}   
	The format, how layout should be displayed in tooltip.

**tooltip**:   
	typeof: bool   
	default: true   
	Option to disable tooltip on hover.


<a name="format-replacements"></a>

# Format Replacements


**{short}**: Short name of layout (e.g. "us"). Equals to {}.

**{shortDescription}**: Short description of layout (e.g. "en").

**{long}**: Long name of layout (e.g. "English (Dvorak)").

**{variant}**: Variant of layout (e.g. "dvorak").

**{flag}**: Country flag of layout.


<a name="examples"></a>

# Examples


    .RS 4
    "sway/language": {
    	"format": "{}",
    },
    
    "sway/language": {
    	"format": "{short} {variant}",
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#language**
