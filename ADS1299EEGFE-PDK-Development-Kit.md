This dev kit includes two boards:
1. An analog front-end board for evaluating the ADS1299
2. A microcontroller-based platform the 1 plugs into

It's not obvious from the TI product info page that the kit requires you to furnish a power supply. Even the user guide conflicts itself on whether or not this is supplied. In any case, the necessary power supply specs are as follows:
* Output voltage: 5.5 VDC to 15 VDC.
* Maximum output current: ≥ 500 mA.
* Output connector: barrel plug (positive center), 2.5-mm I.D. x 5.5-mm O.D. (9-mm insertion depth).

For noise reasons, battery power is preferred to mains power.

I created a 6V power supply:

![Power Supply](https://github.com/alcohen/EEG/blob/main/Images/ADS1299EEG-PDK_Power_Supply.jpeg)

[[images/ADS1299EEG-PDK_Power Supply.jpeg | height = "100px"]]

Using 4 AA cells and the following parts from Amazon:

* [Battery holders](https://smile.amazon.com/gp/product/B07BNMKNQX/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
* [Connectors](https://smile.amazon.com/gp/product/B07V4F9NDK/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)