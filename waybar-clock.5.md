# waybar-clock(5)

waybar-clock, 2023-10-11



<a name="name"></a>

# Name


waybar - clock module


<a name="description"></a>

# Description


**clock** module displays current date and time


<a name="files"></a>

# Files


$XDG_CONFIG_HOME/waybar/config   
	Per user configuration file


<a name="configuration"></a>

# Configuration


1. Addressed by **clock**
.TS
allbox;c c c c
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l
l l l l.
T{
**Option**
T}	T{
**Typeof**
T}	T{
**Default**
T}	T{
**Description**
T}
T{
**interval**
T}	T{
integer
T}	T{
60
T}	T{
The interval in which the information gets polled
T}
T{
**format**
T}	T{
string
T}	T{
**{:%H:%M}**
T}	T{
The format, how the date and time should be displayed. See format options below
T}
T{
**timezone**
T}	T{
string
T}	T{

T}	T{
The timezone to display the time in, e.g. America/New_York. "" represents the system's local timezone. See Wikipedia's unofficial list of timezones &lt;https://en.wikipedia.org/wiki/List_of_tz_database_time_zones&gt;
T}
T{
**timezones**
T}	T{
list of strings
T}	T{

T}	T{
A list of timezones (as in **timezone**) to use for time display, changed using the scroll wheel. Do not specify **timezone** option when **timezones** is specified. "" represents the system's local timezone
T}
T{
**locale**
T}	T{
string
T}	T{

T}	T{
A locale to be used to display the time. Intended to render times in custom timezones with the proper language and format
T}
T{
**max-length**
T}	T{
integer
T}	T{

T}	T{
The maximum length in character the module should display
T}
T{
**rotate**
T}	T{
integer
T}	T{

T}	T{
Positive value to rotate the text label
T}
T{
**on-click**
T}	T{
string
T}	T{

T}	T{
Command to execute when clicked on the module
T}
T{
**on-click-middle**
T}	T{
string
T}	T{

T}	T{
Command to execute when you middle clicked on the module using mousewheel
T}
T{
**on-click-right**
T}	T{
string
T}	T{

T}	T{
Command to execute when you right clicked on the module
T}
T{
**on-scroll-up**
T}	T{
string
T}	T{

T}	T{
Command to execute when scrolling up on the module
T}
T{
**on-scroll-down**
T}	T{
string
T}	T{

T}	T{
Command to execute when scrolling down on the module
T}
T{
**smooth-scrolling-threshold**
T}	T{
double
T}	T{

T}	T{
Threshold to be used when scrolling
T}
T{
**tooltip**
T}	T{
bool
T}	T{
true
T}	T{
Option to enable tooltip on hover
T}
T{
**tooltip-format**
T}	T{
string
T}	T{
same as format
T}	T{
Tooltip on hover
T}
.TE

View all valid format options in **strftime(3)** or have a look &lt;https://fmt.dev/latest/syntax.html#chrono-specs&gt;

2. Addressed by **clock: calendar**
.TS
allbox;c c c c
l l l l
l l l l
l l l l
l l l l.
T{
**Option**
T}	T{
**Typeof**
T}	T{
**Default**
T}	T{
**Description**
T}
T{
**mode**
T}	T{
string
T}	T{
month
T}	T{
Calendar view mode. Possible values: year|month
T}
T{
**mode-mon-col**
T}	T{
integer
T}	T{
3
T}	T{
Relevant for **mode=year**. Count of months per row
T}
T{
**weeks-pos**
T}	T{
integer
T}	T{

T}	T{
The position where week numbers should be displayed. Disabled when is empty. Possible values: left|right
T}
T{
**on-scroll**
T}	T{
integer
T}	T{
1
T}	T{
Value to scroll months/years forward/backward. Can be negative. Is configured under **on-scroll** option
T}
.TE

3. Addressed by **clock: calendar: format**
.TS
allbox;c c c c
l l l l
l l l l
l l l l
l l l l
l l l l.
T{
**Option**
T}	T{
**Typeof**
T}	T{
**Default**
T}	T{
**Description**
T}
T{
**months**
T}	T{
string
T}	T{

T}	T{
Format is applied to months header(January, February,...etc.)
T}
T{
**days**
T}	T{
string
T}	T{

T}	T{
Format is applied to days
T}
T{
**weeks**
T}	T{
string
T}	T{
**{:%U}**
T}	T{
Format is applied to week numbers. When weekday format is not provided then is used default format: '{:%W}' when week starts with Monday, '{:%U}' otherwise
T}
T{
**weekdays**
T}	T{
string
T}	T{

T}	T{
Format is applied to weeks header(Su,Mo,...etc.)
T}
T{
**today**
T}	T{
string
T}	T{
**&lt;b&gt;&lt;u&gt;{}&lt;/u&gt;&lt;/b&gt;**
T}	T{
Format is applied to Today
T}
.TE


<a name="actions"></a>

### Actions


.TS
allbox;c c
l l
l l
l l
l l
l l.
T{
**String**
T}	T{
**Action**
T}
T{
**mode**
T}	T{
Switch calendar mode between year/month
T}
T{
**tz\_up**
T}	T{
Switch to the next provided time zone
T}
T{
**tz\_down**
T}	T{
Switch to the previous provided time zone
T}
T{
**shift\_up**
T}	T{
Switch to the next calendar month/year
T}
T{
**shift\_down**
T}	T{
Switch to the previous calendar month/year
T}
.TE


<a name="format-replacements"></a>

# Format Replacements


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**{calendar}**: Current month calendar
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**{timezoned\_time\_list}**: List of time in the rest timezones, if more than one timezone is set in the config



<a name="examples"></a>

# Examples


1. General

    .RS 4
    "clock": {
    	"interval": 60,
    	"format": "{:%H:%M}",
    	"max-length": 25
    }

2. Calendar

    .RS 4
    "clock": {
    	"format": "{:%H:%M}  ",
    	"format-alt": "{:%A, %B %d, %Y (%R)}  ",
    	"tooltip-format": "<tt><small>{calendar}</small></tt>",
    	"calendar": {
    		"mode"          : "year",
    		"mode-mon-col"  : 3,
    		"weeks-pos"     : "right",
    		"on-scroll"     : 1,
    		"on-click-right": "mode",
    		"format": {
    			"months":     "<span color='#ffead3'><b>{}</b></span>",
    			"days":       "<span color='#ecc6d9'><b>{}</b></span>",
    			"weeks":      "<span color='#99ffdd'><b>W{}</b></span>",
    			"weekdays":   "<span color='#ffcc66'><b>{}</b></span>",
    			"today":      "<span color='#ff6699'><b><u>{}</u></b></span>"
    		}
    	},
    	"actions": {
    		"on-click-right": "mode",
    		"on-click-forward": "tz_up",
    		"on-click-backward": "tz_down",
    		"on-scroll-up": "shift_up",
    		"on-scroll-down": "shift_down"
    	}
    },

3. Full date on hover

    .RS 4
    "clock": {
    	"interval": 60,
    	"tooltip": true,
    	"format": "{:%H.%M}",
    	"tooltip-format": "{:%Y-%m-%d}",
    }


<a name="style"></a>

# Style


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
**#clock**



<a name="troubleshooting"></a>

# Troubleshooting


If clock module is disabled at startup with locale::facet::_S_create_c_locale   
name not valid error message try one of the followings:

.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
check if LC_TIME is set properly (glibc)
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
set locale to C in the config file (musl)


The locale option must be set for {calendar} to use the correct start-of-week, regardless of system locale.


<a name="calendar-in-chinese-alignment"></a>

### Calendar in Chinese. Alignment


In order to have aligned Chinese calendar there are some useful recommendations:

.ie n \{\h'-04'1.\h'+03'\c
.\}
.el \{.IP 1. 4
.\}
Use "WenQuanYi Zen Hei Mono" which is provided in most Linux distributions
.ie n \{\h'-04'2.\h'+03'\c
.\}
.el \{.IP 2. 4
.\}
Try different font sizes and find best for you. size = 9pt should be fine
.ie n \{\h'-04'3.\h'+03'\c
.\}
.el \{.IP 3. 4
.\}
In case when "WenQuanYi Zen Hei Mono" font is used disable monospace font pango tag


Example of working config

    .RS 4
    "clock": {
    	"format": "{:%H:%M}  ",
    	"format-alt": "{:%A, %B %d, %Y (%R)}  ",
    	"tooltip-format": "n<span size='9pt' font='WenQuanYi Zen Hei Mono'>{calendar}</span>",
    	"calendar": {
    		"mode"          : "year",
    		"mode-mon-col"  : 3,
    		"weeks-pos"     : "right",
    		"on-scroll"     : 1,
    		"on-click-right": "mode",
    		"format": {
    			"months":     "<span color='#ffead3'><b>{}</b></span>",
    			"days":       "<span color='#ecc6d9'><b>{}</b></span>",
    			"weeks":      "<span color='#99ffdd'><b>W{}</b></span>",
    			"weekdays":   "<span color='#ffcc66'><b>{}</b></span>",
    			"today":      "<span color='#ff6699'><b><u>{}</u></b></span>"
    		}
    	},
    	"actions": {
    		"on-click-right": "mode",
    		"on-click-forward": "tz_up",
    		"on-click-backward": "tz_down",
    		"on-scroll-up": "shift_up",
    		"on-scroll-down": "shift_down"
    	}
    },


<a name="author"></a>

# Author


Alexis Rouillard &lt;[contact@arouillard.fr](mailto:contact@arouillard.fr)&gt;
