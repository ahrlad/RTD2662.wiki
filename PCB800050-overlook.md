# '50 board 

## Input:

* Analog VGA/YPBPR video in (RGBHV/YPbPr) header
* Two standard def composite/svideo lines (for two separate composite sources or one s-video)
* Standard 5-pin keypad pin header (Pwr, +++, ---, Menu, Source) with pins for red and green leds

## Output

* 40pin TTL interface (24 bit) for HSD050IDW1-style displays

## Pin config 

(Not separately confirmed, double check yourself before trusting my numbers:
* Backlight enable pin: **Pin52**, P6D2
* Panel enable pin: **Pin98**, P5D4
* ACC (reversing) detect pin: **Pin101**, P5D7
* IR pin: **Pin64**, P1D0
* Green Led: **Pin108**, P8D1
* Red Led: **Pin109**, P3D2
* DDCSCL: **Pin58**, P3D0
* DDCSDA: **Pin59**, P3D1
* ADC Keypad: **Pin53**, P6D3, ADC3

## Simplified schematic 

(Also not separately checked or confirmed):

![](https://imgur.com/CwZmjzk.png)

## Board pictures 

(Resized and mirrored so they can be layered for pin tracing. The pics are from somewhat different board revisions but most traces make sense anyway):

![](https://imgur.com/s2g2UKj.png)
![](https://imgur.com/v31VeNf.png)
![](https://imgur.com/6GCVtWs.png)