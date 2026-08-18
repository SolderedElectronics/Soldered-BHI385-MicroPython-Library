# Soldered BHI385 MicroPython Library

| ![Soldered BHI385 Smart IMU Breakout](https://soldered.com/cdn/shop/files/333375_photo_7dd34a.webp?v=1785740755&width=3840) |
| :--------------------------------------------------------------------------------------------------------------------------------: |
|                       [Soldered BHI385 Smart IMU Breakout](https://soldered.com/products/bhi385-smart-imu-breakout)                        |

This 6-axis IMU pairs a 3-axis accelerometer and 3-axis gyroscope (up to ±28 g / ±2000 dps) with an onboard 32-bit ARC EM4 processor that runs sensor fusion locally, outputting higher-level features like 3D orientation, step counting, tap/gesture detection, and activity classification instead of raw data alone. It communicates over I2C at 3.3V, drawing under 500 µA for 50 Hz sensor fusion, and ships with two loadable firmware images for different fusion/gesture profiles. Part of the [Qwiic ecosystem](https://soldered.com/collections/qwiic-ecosystem).

## How to install

---

After [**installing the mpremote package**](https://docs.micropython.org/en/latest/reference/mpremote.html), install the library on your board using the following command:

```sh
  mpremote mip install github:SolderedElectronics/Soldered-BHI385-MicroPython-Library
```
Or, if you're running a Windows OS:

```sh
  python -m mpremote mip install github:SolderedElectronics/Soldered-BHI385-MicroPython-Library
```

### Repository Contents

- **bhi385.py** - MicroPython driver class
- **bhi385_firmware.bin**, **bhi385_firmware_klio.bin** - firmware images loaded onto the BHI385's onboard processor at init (standard fusion vs. KLIO self-learning gesture recognition)
- **package.json** - mip install manifest
- **/Examples** - examples for using the library

### Hardware design

You can find hardware design for this board in the BHI385 hardware repository.

### Documentation

Access library documentation [here](https://docs.soldered.com).

### About Soldered

![Soldered Logo](https://raw.githubusercontent.com/SolderedElectronics/Soldered-Generic-Arduino-Library/dev/extras/Soldered-logo-color.png)

At Soldered, we design and manufacture a wide selection of electronic products to help you turn your ideas into acts and bring you one step closer to your final project. Our products are intented for makers and crafted in-house by our experienced team in Osijek, Croatia. We believe that sharing is a crucial element for improvement and innovation, and we work hard to stay connected with all our makers regardless of their skill or experience level. Therefore, all our products are open-source. Finally, we always have your back. If you face any problem concerning either your shopping experience or your electronics project, our team will help you deal with it, offering efficient customer service and cost-free technical support anytime. Some of those might be useful for you:

- [Web Store](https://www.soldered.com/shop)
- [Tutorials & Projects](https://soldered.com/learn)
- [Documentation](https://docs.soldered.com)

### Open-source license

Soldered invests vast amounts of time into hardware & software for these products, which are all open-source. Please support future development by buying one of our products.

Check license details in the LICENSE file. Long story short, use these open-source files for any purpose you want to, as long as you apply the same open-source licence to it and disclose the original source. No warranty - all designs in this repository are distributed in the hope that they will be useful, but without any warranty. They are provided "AS IS", therefore without warranty of any kind, either expressed or implied. The entire quality and performance of what you do with the contents of this repository are your responsibility. In no event, Soldered (TAVU) will be liable for your damages, losses, including any general, special, incidental or consequential damage arising out of the use or inability to use the contents of this repository.

## Have fun!

And thank you from your fellow makers at Soldered Electronics.
