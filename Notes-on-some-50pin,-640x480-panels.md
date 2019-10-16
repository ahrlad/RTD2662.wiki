In the sub-7" category, there are three useful panels cheaply available for that crisp 4:3 look. Here's a write-up on their respective character traits that need to be kept in mind when using. 

* **AT056TN52 V.3 5.6", 640x480 panel with 24bit color depth**

**Front:**
![](https://imgur.com/IUWDHYx.png)
**Back:**
![](https://imgur.com/CjnKgpU.png)

**Cost:** available from aliexpress for about $25 and up. 

**Driver board:** no working binary firmwares for this resolution exist for the standard '99 board or its siblings. The panels are sometimes sold with a driver board based on an MStar chip.

**Other stuff:** The "52v.3" part is important. There's another panel called AT056TN53v.1 sold which uses an entirely different 40pin cable thingy, and according to Panelook there's another panel called AT056TN52v.2 or something like that, which has some sort of 40pin connector. Tldr: double-check the panel description to make sure it's that revision. 

* **AT050TN22, 5.0", 640x480 panel with 24bit color depth**

**Front:** 
![](https://imgur.com/DQEDsCF.png)
**Back:**
![](https://imgur.com/orFjIGa.png)

**Cost:** available from aliexpress for about $18 and up.

**Driver board:** The panel uses the same pinout and voltages as the AT056TN52v.3, and should work with any board which works with it. 

As mentioned above, these panels don't work with the standard '99 50pin connector boards. This is partly because there's no binary firmware available, but also because of some hardware issues. I've made these panels work with a '99 board by some hardware modding which I'll describe below for reference. 

First, let's look at the pinout of the AT056TN52v.3 and how it matches the 50pin connector on the '99 and '66 boards:

**AT056TN52v.3 pinout:**

![](https://imgur.com/vhyjDGs.png)
![](https://imgur.com/EGSm1x7.png)

While most of the pinout is identical to the 50pin connector of the AT070TN92 and such 50pin panels, three pins are of note here: the MODE pin (no. 8), the power input for the analog circuit AVdd (pin 43) and whatever "polarity select for the line inversion control signal" means; POL (pin 45). Pin 43 and 45 aren't routed on the '99 board for whatever reason, while AVdd provides the wrong voltage for these panels. 

The MODE pin is used to select how to drive the panel either in device enable (DE) mode or HS/VS mode, and is actually there on the standard 800x480 50pin panels as well, I think those panels default to DE mode if the MODE pin's left floating. The 640x480 panels need the pin pulled high or low, or they won't provide a stable picture. I'm honestly not sure what the POL pin does, but it needs to be pulled high or the colors and the line drivers don't work properly? Not sure why, but I couldn't get a decent picture with it floating. 

The backlight/power circuit on the '99 board provides an AVdd voltage that's about the same as the LED anode voltage:

![](https://imgur.com/GzuohWl.png)

This is fine for most 50pin panels, since they want an AVdd voltage of about 10v,

**AT070TN92 Typical Voltages:**

![](https://imgur.com/kYcyXoB.png)

However, these 640x480 panels want about half of that, while the other voltages are pretty much the same;

**AT056TN52v.3 Typical Voltages:**

![](https://imgur.com/CeKHVpV.png)

So, to get a 5v signal to the AVdd line, that's gonna have to come from somewhere off board since the '99 and such don't have any 5v points. Since the panel only requires about 16-24 mA of AVdd, it could be done with an ldo or resistor voltage divider from the LED voltage, or it could be pulled from VIn if the board's powered by a 5v rail. 

You'll notice the VCom, VGH and VGL voltages also differ between the panel specs. I'm not sure what difference it might make to adjust the gate driver voltages, but VCom is a reference voltage that should ideally be adjusted on a per-panel basis. To my eyes however, an AT056TN52v.3 looks great with the above power circuitry once it gets its proper AVdd.

So, while the '99 board can drive these panels, it requires a bit of trickery both in the firmware and hardware departments. The AT056TN52v.3 has a pcb with labeled test points for all signals--it's fairly easy to solder cables onto MODE, POL (which is labeled VCom In or something like that) and AVdd, and route the signals to where they make sense. I think bridging pins 45 and 46 on the pcb might also work since 46 is VCom, but I'm not certain that won't lead to future issues. 

The AT050TN22 does not have any test points to solder stuff to, so that's gonna have to be done on the pcb or cable--however, grounding the LCM metal enclosure might work as an alternative to pulling the MODE pin low.

Now, the attentive reader will object; "did you not specify *three* working 640x480 panels?" and indeed I did! Here's the 

* **ZJ050NA-08C, 5.0", 640x480 panel with 24bit color depth**

**Front:**![](https://imgur.com/cCMaiA0.png)
**Back:** ![](https://imgur.com/BYX05b8.png)

* **Cost:** Available from Aliexpress for about $18 and up

* **Driver board:** No working firmware images, much like the above panels. Sometimes sold with custom MStar driver boards like the ones above.

* **Notes:** Uses the exact same voltages as the AT070TN92, and should therefore work with the standard '99 board with only firmware editing. Why haven't I written about it instead, you ask? Well, it took me a while to figure out what was wrong with the AT056 and AT050 panels, and only after that did I recognize that the ZJ050 panel had a more sensible pinout. So, I've neither bought one yet or tried it with the above firmware timings, which would probably have saved me a lot of time honestly. I do plan on ordering a couple and making sure they work with the same timings.

Anyway this panel is sometimes sold as an "alternative to AT050TN22" and stuff like that, so you might search for one of these panels and find the other one. Easy distinction is that the AT050TN22 panel has its cable on the right side when viewed from the front, while the ZJ050NA-08C has its cable centered. 
