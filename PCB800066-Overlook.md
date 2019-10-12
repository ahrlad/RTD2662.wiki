# '66 board 

## Input:

* Analog VGA/YPBPR video in (RGBHV/YPbPr) header
* Two standard def composite/svideo lines (for two separate composite sources or one s-video)
* Standard 5-pin keypad pin header (Pwr, +++, ---, Menu, Source) with pins for red and green leds

## Output

* 50Pin TTL interface (24 bit) for AT070TN92-style displays

## Pin config 

(Not separately confirmed, double check yourself before trusting my numbers:
* Backlight enable pin: **108**, P8D1
* TTL Panel enable pin: **Pin110**, P3D3
* TTL U/D scan direction sel: **Pin98**, P5D4
* TTL L/R scan selection sel: **Pin99**, P5D5
* ACC (reversing) detect pin: **Pin101**, P5D7
* IR pin: **Pin64**, P1D0
* Green Led: **Pin65**, P1D1
* Red Led: **Pin52**, P6D6
* DDCSCL: **Pin58**, P3D0
* DDCSDA: **Pin59**, P3D1
* ADC Keypad: **Pin53**, P6D3, ADC3

## Simplified schematic 

![](https://imgur.com/yaThYBX.png)

Much like the PCB800099, differences being that backlight enable is pin 108 rather than 111, and the current limiting resistor is 2.2 ohms (1.0 ohms on the '99). This should mean backlight current is limited to about 40 mA.

# Board pictures 

(Resized and mirrored so they can be layered for pin tracing. The pics are from somewhat different board revisions but most traces make sense anyway):

![](https://imgur.com/pvUfQFz.png)
![](https://imgur.com/AkuTnmo.png)
![](https://imgur.com/FiijgGY.png)