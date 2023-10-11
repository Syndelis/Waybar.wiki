# waybar-cava(5)

waybar-cava, 2023-10-11



<a name="name"></a>

# Name


waybar - cava module


<a name="description"></a>

# Description


**cava** module for karlstav/cava project. See it on github: https://github.com/karlstav/cava.



<a name="files"></a>

# Files


$XDG_CONFIG_HOME/waybar/config   
	Per user configuration file


<a name="additional-files"></a>

# Additional Files


libcava lives in:

.ie n \{\h'-04'1.\h'+03'\c
.\}
.el \{.IP 1. 4
.\}
/usr/lib/libcava.so or /usr/lib64/libcava.so
.ie n \{\h'-04'2.\h'+03'\c
.\}
.el \{.IP 2. 4
.\}
/usr/lib/pkgconfig/cava.pc or /usr/lib64/pkgconfig/cava.pc
.ie n \{\h'-04'3.\h'+03'\c
.\}
.el \{.IP 3. 4
.\}
/usr/include/cava



<a name="configuration"></a>

# Configuration


.TS
allbox;c c c c
l l l lx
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
**cava\_config**
T}	T{
string
T}	T{

T}	T{
Path where cava configuration file is placed to
T}
T{
**framerate**
T}	T{
integer
T}	T{
30
T}	T{
rames per second. Is used as a replacement for **interval**
T}
T{
**autosens**
T}	T{
integer
T}	T{
1
T}	T{
Will attempt to decrease sensitivity if the bars peak
T}
T{
**sensitivity**
T}	T{
integer
T}	T{
100
T}	T{
Manual sensitivity in %. It's recommended to be omitted when **autosens** = 1
T}
T{
**bars**
T}	T{
integer
T}	T{
12
T}	T{
The number of bars
T}
T{
**lower\_cutoff\_freq**
T}	T{
long integer
T}	T{
50
T}	T{
Lower cutoff frequencies for lowest bars the bandwidth of the visualizer
T}
T{
**higher\_cutoff\_freq**
T}	T{
long integer
T}	T{
10000
T}	T{
Higher cutoff frequencies for highest bars the bandwidth of the visualizer
T}
T{
**sleep\_timer**
T}	T{
integer
T}	T{
5
T}	T{
Seconds with no input before cava main thread goes to sleep mode
T}
T{
**method**
T}	T{
string
T}	T{
pulse
T}	T{
Audio capturing method. Possible methods are: pipewire, pulse, alsa, fifo, sndio or shmem
T}
T{
**source**
T}	T{
string
T}	T{
auto
T}	T{
See cava configuration
T}
T{
**sample\_rate**
T}	T{
long integer
T}	T{
44100
T}	T{
See cava configuration
T}
T{
**sample\_bits**
T}	T{
integer
T}	T{
16
T}	T{
See cava configuration
T}
T{
**stereo**
T}	T{
bool
T}	T{
true
T}	T{
Visual channels
T}
T{
**reverse**
T}	T{
bool
T}	T{
false
T}	T{
Displays frequencies the other way around
T}
T{
**bar\_delimiter**
T}	T{
integer
T}	T{
0
T}	T{
Each bar is separated by a delimiter. Use decimal value in ascii table(i.e. 59 = ";"). 0 means no delimiter
T}
T{
**monstercat**
T}	T{
bool
T}	T{
false
T}	T{
Disables or enables the so-called "Monstercat smoothing" with of without "waves"
T}
T{
**waves**
T}	T{
bool
T}	T{
false
T}	T{
Disables or enables the so-called "Monstercat smoothing" with of without "waves"
T}
T{
**noise\_reduction**
T}	T{
double
T}	T{
0.77
T}	T{
Range between 0 - 1. The raw visualization is very noisy, this factor adjust the integral and gravity filters to keep the signal smooth. 1 - will be very slow and smooth, 0 - will be fast but noisy
T}
T{
**input\_delay**
T}	T{
integer
T}	T{
2
T}	T{
Sets the delay before fetching audio source thread start working. On author machine Waybar starts much faster then pipewire audio server, and without a little delay cava module fails due to pipewire is not ready
T}
T{
**ascii\_max\_range**
T}	T{
integer
T}	T{
7
T}	T{
It's impossible to set it directly. The value is dictated by the number of icons in the array **format-icons**
T}
T{
**data\_format**
T}	T{
string
T}	T{
asci
T}	T{
It's impossible to set it. Waybar sets it to = asci for internal needs
T}
T{
**raw\_target**
T}	T{
string
T}	T{
/dev/stdout
T}	T{
It's impossible to set it. Waybar sets it to = /dev/stdout for internal needs
T}
.TE

Configuration can be provided as:
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
The only cava configuration file which is provided through **cava\_config**. The rest configuration can be skipped
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
Without cava configuration file. In such case cava should be configured through provided list of the configuration option
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
Mix. When provided both And cava configuration file And configuration options. In such case waybar applies configuration file first then overrides particular options by the provided list of configuration options



<a name="actions"></a>

# Actions


.TS
allbox;c c
l lx.
T{
**String**
T}	T{
**Action**
T}
T{
**mode**
T}	T{
Switch main cava thread and fetching audio source thread from/to pause/resume
T}
.TE


<a name="dependencies"></a>

# Dependencies


.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
iniparser
.ie n \{\h'-04'·\h'+03'\c
.\}
.el \{.IP · 4
.\}
fftw3



<a name="solving-issues"></a>

# Solving Issues


.ie n \{\h'-04'1.\h'+03'\c
.\}
.el \{.IP 1. 4
.\}
On start Waybar throws an exception "error while loading shared libraries: libcava.so: cannot open shared object file: No such file or directory".
It might happen when libcava for some reason hasn't been registered in the system. sudo ldconfig should help
.ie n \{\h'-04'2.\h'+03'\c
.\}
.el \{.IP 2. 4
.\}
Waybar is starting but cava module doesn't react on the music

1. In such case for at first need to make sure usual cava application is working as well
2. If so, need to comment all configuration options. Uncomment cava_config and provide the path to the working cava config
3. You might set too huge or too small input_delay. Try to setup to 4 seconds, restart waybar and check again 4 seconds past. Usual even on weak machines it should be enough
4. You might accidentally switched action mode to pause mode


<a name="rising-issues"></a>

# Rising Issues


For clear understanding: this module is a cava API's consumer. So for any bugs related to cava engine you should contact to Cava upstream(https://github.com/karlstav/cava)   
with the one Exception. Cava upstream doesn't provide cava as a shared library. For that this module author made a fork libcava(https://github.com/LukashonakV/cava).   
So the order is:
.ie n \{\h'-04'1.\h'+03'\c
.\}
.el \{.IP 1. 4
.\}
cava upstream
.ie n \{\h'-04'2.\h'+03'\c
.\}
.el \{.IP 2. 4
.\}
libcava upstream.

In case when cava releases new version and you're wanna get it, it should be raised an issue to libcava(https://github.com/LukashonakV/cava) with title   
[Bump]x.x.x where x.x.x is cava release version.


<a name="examples"></a>

# Examples


    .RS 4
    "cava": {
    	//"cava_config": "$XDG_CONFIG_HOME/cava/cava.conf",
    	"framerate": 30,
    	"autosens": 1,
    	//"sensitivity": 100,
    	"bars": 14,
    	"lower_cutoff_freq": 50,
    	"higher_cutoff_freq": 10000,
    	"method": "pulse",
    	"source": "auto",
    	"stereo": true,
    	"reverse": false,
    	"bar_delimiter": 0,
    	"monstercat": false,
    	"waves": false,
    	"noise_reduction": 0.77,
    	"input_delay": 2,
    	"format-icons" : ["▁", "▂", "▃", "▄", "▅", "▆", "▇", "█" ],
    	"actions": {
    		"on-click-right": "mode"
    	}
    },
