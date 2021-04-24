User Manual [here](https://www.ti.com/lit/pdf/slau443). <p>
Software downloads [here](https://www.ti.com/tool/ADS1299EEGFE-PDK#order-start-development).

This dev kit includes two boards:
1. An analog front-end board for evaluating the ADS1299
2. A microcontroller-based platform the 1 plugs into

It's not obvious from the TI product info page that the kit requires you to furnish a power supply. Even the user guide conflicts itself on whether or not this is supplied. In any case, the necessary power supply specs are as follows:
* Output voltage: 5.5 VDC to 15 VDC.
* Maximum output current: ≥ 500 mA.
* Output connector: barrel plug (positive center), 2.5-mm I.D. x 5.5-mm O.D. (9-mm insertion depth).

For noise reasons, battery power is preferred to mains power.

I created a 6V power supply:

<figure>
<a href="url"><img src="https://github.com/alcohen/EEG/blob/main/Images/ADS1299EEG-PDK_Power_Supply.jpeg" align="left" height="300"></a>
</figure>

<p>
Using 4 AA cells and the following parts from Amazon:

-- [Battery holders](https://smile.amazon.com/gp/product/B07BNMKNQX/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1) <p>
-- [Connectors](https://smile.amazon.com/gp/product/B07V4F9NDK/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)

Install the [three files](https://www.ti.com/tool/ADS1299EEGFE-PDK?keyMatch=ADS1299EEGFE-PDK&tisearch=search-everything#order-start-development) located on the TI website.

Attach the power supply.

Attach the USB.

(The user manual mentions in 3.3.1 that you'll be asked to use a wizard to find the USB drivers. At least on my system, they were already installed by the installer so I was just able to move to running the executable.)

Fire up the ADS1299EEG-FE.exe software
</p>