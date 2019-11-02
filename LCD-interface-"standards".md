When using the RTD2660 and driver boards based on it, you need to figure out how to pump the pixels from the scaler to the display.

Modern displays are nowadays usually based on Mipi DSI or eDP, with the former popular for smaller mobile displays and the latter for stuff like tvs and monitors. The RTD2660 can handle none of them. Instead it communicates with older and slightly more primitive interfaces; parallel RGB (commonly called TTL displays) or FPD-Link (commonly called LVDS displays). The interfaces are only somewhat standardized, since devices are often designed with a custom display in mind. However, manufacturers sometimes make displays that are compatible with their own or others' displays, so there are interface/connector variants that are much easier to use than others. Here, I'll be focusing primarily on the most common TTL interfaces/connectors and which standard boards work with them. 

First, some terminology. TTL and LVDS aren't protocols, they just describe the signal type that the display uses. 

The TTL panels require a separate line for every pixel bit depth, with separate lines for red, green and blue signals, meaning color information usually needs between 16 and 24 pins. In addition to the pixel color signals, they also require either a pixel clock or hsync and vsync signals to sync the refresh rate, voltage for digital circuitry and backlight driver, and some random stuff (touch panel pins, scan mirroring selection pins, etc). This means they need lots of signal lines, typically implemented in a flat cable of 34-61-or-so signals, but means the displays can be driven from very slow and simple circuitry, though the slow communication limits panel resolution to, commonly, 1024x600 or lower. The communication type is variously referred to as parallel RGB, Mipi DPI or TTL, and panels with the standard are found in all sorts of old or cheap display thingies: car monitors, digital photo frames, GPS navigators and such. 

LVDS refers to low voltage differential signalling, where each communication signal has separate positive and negative components, just as in an ethernet or HDMI cable. LVDS signals can be made much faster, which cuts down on the necessary number of signals--typically, an lvds display uses between two and five twisted pairs of signals, along with power lines. There are panels using a flat cable connector, notably the 7", 1024x600 displays mentioned below, but more commonly the cable looks something like this: 

![](https://i.imgur.com/qP9xDjK.png)

with a bundle of twisted pairs connected to a flat connector of some sort. Displays of this kind is typically found in slightly older laptop displays (before eDP became common), older android tablets (such as the 2012 Nexus 7), and any industrial display using a resolution of 1280x800 or above. 

**50pin TTL displays**

The 50pin semi-standard is very common among displays varying from 5"-10.4" sizes or so, and resolutions from 480x272 to 1024x600 or thereabouts. If you buy a cheap "Raspberry pi monitor DIY" or something, you're very likely to get one of these. As an example, here's what they usually look like: ![](https://ae01.alicdn.com/kf/HTB1ZU25QVXXXXXfaFXXq6xXFXXXG/206286454/HTB1ZU25QVXXXXXfaFXXq6xXFXXXG.jpg)

The flat cable sticks out from the panel assembly, and can be connected straight into the 50pin connector of the PCB800099 board and other board variants with the same connector. The pin map looks like this: 

> * 1-2: LED backlight anode
> * 3-4: Led backlight cathode
> * 5: Gnd
> * 6: VCom (common voltage)
> * 7: DVdd (digital circuit voltage)
> * 8: MODE (data enable/hsync+vsync mode selection)
> * 9: Data input enable
> * 10: Vsync
> * 11: Hsync
> * 12-35: B7:0,G7:0,R7:0 (*note 1)
> * 36: Gnd 
> * 37: DClk (data clock)
> * 38: Gnd
> * 39: Left/right scan direction selection
> * 40: Up/down scan direction selection
> * 41: VGH (gate on voltage)
> * 42: VGL (gate off voltage)
> * 43: AVdd (analog circuit power)
> * 44: Reset
> * 45: Polarity select (or NC depending on panel)
> * 46: Vcom
> * 47: Dithering (or NC)
> * 48: Gnd
> * 49-50: Nc

*(note 1) The color order can differ among displays. The rtd2660 firmware can be configured to reverse the color order easily. 

There are a few things to unpack here. First, you may notice that the display needs a few different voltages. More specifically, these are:
Dvdd:    3.3v
AVdd:   10.4v
VGH:    15.0v
VGL:   -10.0v
VCom:    4.0v

Which makes it seem like it'd be kind of a pain to find a driver chip for. On the PCB800099 board, the VGH and VGL voltages are made from charge pumps made out of diodes and passives, and pumped out from the switching voltage of the backlight boost converter. That setup is notably missing from the 40pin PCB800050 board, and the 40pin lcd variants typically don't require the more boutique voltages, instead having the necessary circuitry integrated on their flat cables. 

50pin parallel RGB displays include the following useful variants:
* AT050TN22: 5.0", 640x480 panel. Compatibles include ZJ050NA-08C
* EJ050NA-01G: 5.0", 800x480 panel (careful! most screens matching this size/resolution are 40pin variants)
* AT056TN56: 5.6", 640x480 panel
* AT065TN14: 6.5", 800x480 panel
* AT070TN90-94: 7.0", 800x480 (lots of compatibles exist)
* AT080TN52: 8.0", 800x600 panel

**EDIT: not all above panels work with the '99 board due to annoying hardware stuff and voltage requirements. Never trust my stuff without doing research by yourself**

**I did a write-up on the 640x480 screens in this wiki which addresses some of this.**


**40pin TTL displays**

This semi-standard is very similar, but not identical to the one above. It puts a bit of driver circuitry onto the FFC cable, which means it can cut out a bunch of pins, like here with the HSD050IDW1 display:

![](https://imgur.com/eMuoY8r.jpg)

Which means they can be driven from tinier boards such as the PCB800050, which hasn't got the gate driver charge pump circuitry. 

The pinout is this: 
> * 1:     LED backlight anode
> * 2:     Led backlight cathode
> * 5-12:  R0:R7
> * 13-20: G0:G7
> * 21-28: B0:B7
> * 29:    Gnd
> * 30:    DClk
> * 31:    On/off
> * 32:    Hsync
> * 33:    Vsync
> * 34:    Data enable
> * 35:    Nc
> * 36:    Gnd
> * 37-40: Nc/analog resistive touchpad pins

Nice and clean, very few unnecessary pins. In general, 40pin TTL displays can be driven by a board with a 50pin connector with an adapter board (without any electronics on it), while the reverse would only be possible with added circuitry for the gate drivers. 

The available displays are mostly 5:3 thingies such as: 
* Diverse selection of cheap, crappy 4.3", 480x272 panels 
* HSD050IDW1: 5.0", 800x480 display (dozens of compatibles!)
* 7.0", 1024x600 panels exist, but aren't easy to identify. Watch out for lvds displays!

The simplicity of the interface has made the interface popular for things like RPi displays (which can drive this with only a backlight driver added) and Adafruit lcd setups. Manufacturers make fresh new 5" and 4.3" modern ips displays with 800x480 which uses this interface, but they don't usually come with usable part names or datasheets. They look great though!

**Warning: the 40pin LVDS semi-standard**

Some RTD2660 board variants and 40pin/50pin adapter boards come with a 40pin connector compatible with the above standard, while most 40pin connectors are instead for driving LVDS screens. For instance, this board: 
![](https://ae01.alicdn.com/kf/HTB1ijXKKaSWBuNjSsrbq6y0mVXa0.jpg)

*can't* drive a 40pin TTL display (without an adapter to the 50pin connector). The 40pin connector of the above board is used with 40pin LVDS displays, such as the 

* EJ070NA-01J: 7.0", 1024x600 panel (with lots of compatibles). Most lvds panels don't come with an attached flat cable, but these panels do. 

**60pin TTL displays** 

Some TTL displays come with a 60pin TTL connector. Most of the display size/resolution variants are available as 50pin screens, but afaik the 
* HSD070ISN1-B01: 7.0", 800x600 panel (and compatibles) 

Are only available with 60pin connectors. The additional pins are used for gamma correction stuff, and adapter boards are available that can make these screens work from a driver board with a 50pin connector. These adapter boards have a trimpot on them, for the gamma stuff I guess? 

There are also some driver boards that come with a 60pin connector on the board, or sometimes both a 50pin and a 60pin connector. 

