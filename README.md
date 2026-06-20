# mini-enviromentl-sensor
I built this mini environmental sensor to learn more about PCB design and IoT devices. Using an ESP32-C3, BME280, and SGP40, it measures temperature, humidity, air pressure, and air quality. It's battery-powe rechargeable via USB-C, and designed to be compact, low-power, and practical for everyday use.
# Mini Environmental Sensor

A small environmental monitoring device I designed from scratch using the ESP32-C3. The goal of this project was to learn PCB design, battery management, sensor integration, and embedded systems while building something useful.

> ⚠️ **Current Status:** The hardware design is mostly complete, but the firmware is still a work in progress. Coding has been the biggest challenge for me so far, and I'm still learning how to properly communicate with the sensors, manage power, and send data over Wi-Fi.



![alt text](<Screenshot From 2026-06-20 20-54-34.png>)

---

![alt text](<Screenshot From 2026-06-20 20-53-26.png>)

- ESP32-C3-WROOM-02 microcontroller
- BME280 temperature, humidity, and pressure sensor
- SGP40 air quality sensor
- USB-C charging
- LiPo battery support
- Custom compact PCB
- Low-power design
- Push button interface

---

## Why I Built This

I'm a teenager who enjoys electronics, programming, and PCB design. I wanted to challenge myself by designing a complete device instead of only using development boards.

The idea was simple: create a small sensor that can monitor environmental conditions while teaching me more about electronics engineering.

This project gave me hands-on experience with:

- KiCad schematic design
- PCB layout and routing
- Power management
- Surface-mount components
- Hardware debugging
- Embedded systems

---

## Hardware

### Main Controller
- ESP32-C3-WROOM-02

### Sensors
#### BME280
- Temperature
- Humidity
- Atmospheric Pressure

#### SGP40
- Air Quality Monitoring
- VOC Detection

### Power System
- USB-C input
- LiPo battery connector
- Battery charging circuit
- 3.3V power regulation

---

## Software Status

The hardware side of this project has gone much smoother than the software side.

To be honest, coding has been the hardest part for me. I'm still learning how to write firmware that properly reads sensor data, handles I²C communication, manages power efficiently, and connects to Wi-Fi reliably.

The project isn't finished yet, but every bug and failed upload has taught me something new. That's one of the reasons I'm sharing this project publicly—to document my progress and learn from others.

If you have experience with ESP32 development and notice something that could be improved, feel free to open an issue or share suggestions.

---

## Project Progress

- [x] Schematic design
- [x] PCB layout
- [x] 3D PCB verification
- [x] Manufacturing files generated
- [ ] Firmware development
- [ ] Sensor data validation
- [ ] Battery life testing
- [ ] Enclosure design
- [ ] Web dashboard

---

![alt text](<Screenshot From 2026-06-20 20-14-48.png>)

This project taught me that building hardware is only part of the challenge. Getting the software to work reliably can sometimes take even longer than designing the PCB.

Even though the project is still in development, I've learned a lot about electronics, troubleshooting, and persistence.

---

## Future Plans

- Real-time web dashboard
- Data logging
- Mobile app integration
- Better power optimization
- Custom enclosure
- OTA firmware updates

---

## License

Open-source hardware and software.

Feel free to learn from it, modify it, and build your own version.

---

**Designed by Jabez Industries**

*Built to learn, experiment, and improve my electronics and embedded systems skills.*