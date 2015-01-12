

Oscillator
----------
ST's [AN2867 oscillator design guide](http://www.st.com/web/en/resource/technical/document/application_note/CD00221665.pdf) was used as reference.

### Gain Margin

STM32F4 oscillator transconductance g<sub>m</sub> is 5 mA/V.

[Cardinal CX532 series](http://www.cardinalxtal.com/uploads/files/cx532a.pdf) crystal claims a max shunt capacitance of 7 pF. Digi-Key stocks the [CX532Z-A2B3C5-70-8.0D18](http://www.digikey.com/product-detail/en/CX532Z-A2B3C5-70-8.0D18/370-1169-1-ND/3749186) - 8 MHz, 18 pF load caps, -40 to 85 deg C operating temp!

Per AN2867, g<sub>mcrit</sub> = 4 x 150 x (2 x pi x 8e6)^2 * (7e-12 + 18e-12)^2 = 9.4748e-4, so g<sub>margin</sub> = 5 / g<sub>mcrit</sub> = 5277.1, which is very good.

### Drive Level

Lazy, so will assume it's safe unless it breaks.


USB
---
According to [UM1021](http://www.st.com/st-web-ui/static/active/jp/resource/technical/document/user_manual/CD00289278.pdf), the F4's built-in USB PHY supports FS only and requires an external PHY for HS operation. FC v3.9 implements the former.

Fairchild's [AN-5052](https://www.fairchildsemi.com/application-notes/AN/AN-5052.pdf) and Silabs' [AN-0046](http://www.silabs.com/Support%20Documents/TechnicalDocs/AN0046.pdf) appnotes were used as reference. v3.9, a two-layer board, will be manufactured at 0.8mm (31mil) board thickness, driving the 24/6 USB trace width/spacing dimensions. Even 31mil is too far for us to achieve Zo = 50 Ohm with reasonable trace widths, so we may have to fiddle with the termination resistors.