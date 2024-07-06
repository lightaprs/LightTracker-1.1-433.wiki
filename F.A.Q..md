## FAQ

## Q. Is 70cm LoRa APRS compatible with the 2m classic APRS system?

A. Unfortunately, no. The LoRa APRS system uses 433.775 MHz worldwide (with some exceptions), while the legacy AFSK APRS system uses 144.800 MHz in Europe and 144.390 MHz in North America. Additionally, the modulations are different, so they are not compatible. You cannot use a LoRa Tracker with a 2m APRS iGate.

## Q. Why should I use 433 MHz LoRa APRS instead of legacy 144 MHz AFSK APRS ? 

A. There are several reasons :) First of all, setting up a LoRa APRS iGate or Digipeater is easier and cheaper than AFSK APRS. Second, a LoRa receiver can successfully receive and decode a useful LoRa signal up to 20 dB below the noise level, resulting in a receiver sensitivity of a maximum of -149 dBm. This is a significant improvement compared to the maximum FSK sensitivity of approximately –125 dBm to -130 dBm. With the FSK receiver, the signal can only be successfully decoded if the useful signal is approximately.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/97de10fe-2029-4f51-b0f3-bda3c6501793)

Finally, LoRa modules have much better energy consumption compared to AFSK radio modules.

## Q. How can I track my device?

A. Modulation is different but it's still APRS and you can track your devices on aprs.fi

<img width="428" alt="image" src="https://github.com/lightaprs/LightTracker-1.1-433/assets/48382675/a237eab8-4cf4-408b-813c-6e59ae8fda01">

## Q. I need a tracker only; should I set up an iGate too?

A. If there are LoRa iGates in your neighborhood/area or a LoRa digipeater on a hilltop facing your location, you don't need to set up an iGate. If not, you should purchase a [LightTracker Plus](https://github.com/lightaprs/LightTracker-Plus-1.0) or something else and set up it as an iGate.

## Q. How can I find LoRa iGates in my area?

A. Check out [aprs.fi](https://aprs.fi) and look for symbols containing letter "L".

<img width="759" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/f66cd21c-49a6-4bf3-a78c-9824579aac1e">

## Q. Is LightTracker-1.1 433 MHz and LightTracker Plus and firmware is compatible with other LoRa APRS Trackers, iGates and Digipeaters.

A. Yes, they are compatible.

## Q. Is LightTracker-1.1 433 MHz upgraded version of [LightAPRS Tracker-1.0](https://github.com/lightaprs/LightAPRS-1.0)?

**A.** Not exactly. LightTracker 1.0 was only supporting 868/915/923 MHz mostly ISM bands and not 433 MHz. LightTracker-1.1 433 is supporting 433 MHz. Also with LightTracker 1.1, we are not using BMP180 as pressure/temperature sensor anymore, using [H303B](https://hoperf.com/sensor/temperature_sensor/HP303B.html) instead.

## Q. What is Pico Balloon?

**A.** A pico balloon is a small beacon tied to a relatively normal balloon filled with helium or hydrogen. The beacon is very light and can contain various sensors measuring basic atmospheric variables – there are no limits to your creativity. The data is obtained by radio transmission using unlicensed or licensed bands. When inflated correctly, the balloon can rise up to 10 kilometers (with party balloons), where it floats and drifts with the air streams. A pico balloon presents a very interesting challenge for makers – be it working with the limited weight, limited power options or radio communication. Join https://groups.io/g/picoballoon mail group to learn more about the pico balloon hobby.

## Q. Do I need a permission to launch a pico balloon?

A. No you don't. Since pico balloons are very small and light, you are FAA 101 exempt. Please check out [this page](https://medium.com/loonar-technologies/faa-101-how-to-legally-get-your-high-altitude-balloon-to-near-space-742a0acf0c45) for detailed info.

## Q. Is LightTracker-1.1 433MHz  frequency agile like LightAPRS ?

**A.** Yes it's. LightTracker's software (open source) automatically change LoRa region settings based on GPS location.

![](https://picoballoonist.files.wordpress.com/2021/07/lorawan-light-tracker-test.jpeg?w=600)

## Q. What about power consumption?

**A.** Very very low. Since LoRa modules TX powers are limited (max power 22 dBm) by law/regulations, our module draw very little current even transmitting (~110 mA) So a small (5 V, 50 mA) solar panel and two serial connected super caps (3V, 3.3F) enough to power it.

## Q. What are LoRa and LoRaWAN?

**A.** LoRa is a wireless modulation technique derived from Chirp Spread Spectrum (CSS) technology. It encodes information on radio waves using chirp pulses - similar to the way dolphins and bats communicate! LoRa modulated transmission is robust against disturbances and can be received across great distances.

LoRaWAN is a Media Access Control (MAC) layer protocol built on top of LoRa modulation. It is a software layer which defines how devices use the LoRa hardware, for example when they transmit, and the format of messages.

LoRaWAN is suitable for transmitting small size payloads (like sensor data) over long distances. LoRa modulation provides a significantly greater communication range with low bandwidths than other competing wireless data transmission technologies. The following figure shows some access technologies that can be used for wireless data transmission and their expected transmission ranges vs. bandwidth.

Check out TTN's "["What are LoRa and LoRaWAN"](https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/)" page for more info in plain english :) https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/

![](https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/bandwidth-vs-range.png)

For more detailed info, please check out following links:

https://lora-alliance.org/about-lorawan/

https://www.youtube.com/watch?v=hMOwbNUpDQA (LoRa / LoRaWAN De-Mystified / Tutorial)

https://youtu.be/cUhAyyzlv2o?list=PLmL13yqb6OxdeOi97EvI8QeO8o-PqeQ0g (LoRa/LoRaWAN tutorials)

![image](https://user-images.githubusercontent.com/48382675/131250360-9e2c0814-0594-4bb8-b240-cb57c3db777d.png)

## Support

If you have any questions or need supoort, please contact support@lightaprs.com