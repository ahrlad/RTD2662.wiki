# Board variants

There's a plethora of controller boards based on the RTD2660/2 chip available. The boards mainly differ in their functionality in these respects: 

### Video input connectors
The chip can handle the following inputs:
* One digital video8/ITU656, standard def video
* One HDMI/TMDS with spdif/i2s and cec support. (this is technically rtd2662 only, but if so, the chip markings aren't always accurate.)
* Two analog RGB/VGA/YPBPR video inputs of up to 1080p rez
* Four Y/C analog standard def video inputs (allowing four composite signals or two s-video)

In available boards, only a few of these are generally wired up. 

### LCD interface/connector combination
There's another page on LCD interface semi-standards. in short, the output is
* TTL/Parallel RGB/MIPI DPI digital output interface, up to 24 bit color, *or*
* LVDS interface of 1-4 differential signals plus clock signal

A single board can have multiple lcd connectors, but the firmware's always configured to only work with one of them. If there's a 2.0mm pin header on the board, that's for LVDS cables, while the flat cable connectors can be either for LVDS or TTL panels. 

### Other stuff
* Audio functionality of some sort--speaker amp, headphone amp, analog input or digital/hdmi only. This isn't handled by the chip (except for HDMI-to-spdif stripping) but stuff like volume and mute can be implemented in the firmware through gpio/pwm.
* Backlight driver--different panels use different backlight driver voltages, depending on whether they're using CCFL or WLED lighting, and if some part of the driver circuit is stuffed in the lcd assembly or flat cable. 
* Voltage input tolerance. Most boards use the LM2576 as the main switching regulator, which can handle pretty high input voltages
* Pin configuration. The pin settings for backlight enable and lcd panel enable tend to be different for every board for some reason. Therefore, binary firmwares for different boards usually aren't compatible.

## The boards

There are too many boards out there for a comprehensive overview. The ones listed below are the ones I find most usable due to some combination of cost, availability, functionality and dimensions. 


### The '99 board 
![](https://imgur.com/EG41lth.jpg)

The *PCB800099*, aka the *VS-TY2662-v1*, is the most common board available, which is probably why it's among the cheapest--it's not uncommon to find listings for under $10. With its LVDS pin header and 50pin flat connector, this ubiquitous board can handle the vast majority of weird lcds and input formats;
* Input: one VGA, one HDMI, two composite video (or one s-video)
* Plug-straight-in support for 50pin TTL panels (that have the correct interface and firmware configuration). Adapter boards exist to connect the 50pin connector to 40pin TTL (HSD050IDW1 and compatibles), 60pin TTL (HSD062IDW1-A02 and compatibles) and 40pin LVDS (AT070TNA2 and compatibles) panels, while there are lots of cables wired to connect the LVDS pin header to your LVDS panel of choice. 
* Dimensions: a fairly hefty 90.6mm x 65.6mm footprint. Also the connectors take a lot of headroom, so take that into account if using it. 

### The '50 board
![](https://imgur.com/6Ukb3Fs.jpg)

The *PCB800050* aka the *VS-TY040-V1* is notable mainly for its small size and cheapness. It's mainly used in car 
* Input: one analog/VGA pin header, two composite video (or one s-video), also on pin header. These boards usually come with pin header connectors to connect vga and power cables etc. 
* Output: 40pin TTL panels (HSD050IDW1/compatibles) **only**. The driver circuitry needed to run the 50pin TTL panels isn't on this board, and afaik there aren't premade adapter boards available. 
* Dimensions: a lean and mean 83mm x 58 mm, with no cumbersome connectors to worry about.

### The '66 board
![](https://imgur.com/C7xOeuU.jpg)

The *PCB800066* aka the *VS-TY50-V1* has the same input pin headers as the '50 board, but comes with the full-featured 50pin connector, ready for your AT065TN14 or AT056TN52v.3 or any of the great many panels that come with compatible interfaces. The board is nowhere near as common as the '99 board, and will probably cost you somewhere between $15-$24, but the
* Dimensions: a minuscule 77.2mm x 44.3mm 
might be small enough to fit into your pocket xbox or whatever you're into.

**To do: **
Keypad/leds
Different pins for backlight and panel enable
