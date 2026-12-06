# Smart Green Zone Guardian

An IoT-based fire and illegal logging detection system for forests, plantations and protected green zones.

<img src="project-motion.gif" width="920" alt="Sensor readings travel from a leaf to a monitoring station." />

## Project team

Smart Green Zone Guardian was built by a team of five.

| Contributor | Profile |
| --- | --- |
| Aayush Borkar | Team member |
| Aditya Mestry | Team member |
| Jay Sharma | Team member |
| Zameer Shaikh | Team member, [GitHub](https://github.com/Zameer17), [LinkedIn](https://www.linkedin.com/in/zameer-shaikh-1a9482345) |
| Rohit Vishwakarma | Team member, [GitHub](https://github.com/ATOMIC7878), [LinkedIn](https://www.linkedin.com/in/rohit-vishwakarma-207476345/) |

The original project repository is [Zameer17/Smart-Green-Zone-Guardian](https://github.com/Zameer17/Smart-Green-Zone-Guardian). This repository is Rohit Vishwakarma's copy, with the project report, circuit diagram and firmware organised for easy reading.

## Overview

Smart Green Zone Guardian monitors temperature, humidity, smoke, gas concentration, sound and vibration to catch early fire risk and signs of illegal logging. Readings go to a cloud dashboard for remote monitoring, and critical events trigger SMS alerts. It uses low-cost hardware, embedded programming and cloud connectivity, so it can scale to many sites.

## The problem

Forests and green zones face rising temperatures and dry conditions, late detection of fires, illegal logging in remote areas, and heavy reliance on manual patrols and delayed reporting. Traditional monitoring is expensive, limited in coverage or slow to respond. The project aims for continuous, automated, real-time monitoring.

## The solution

- Detect fire-prone conditions before flames spread
- Identify unauthorised logging activity
- Provide 24x7 remote monitoring
- Send instant SMS alerts during critical events

## How it works

<img src="workflow.gif" width="920" alt="Smart Green Zone Guardian workflow: Sense, then Evaluate, then Display, then Notify." />

An ESP32 does the sensing, processing and communication. The system has four functional blocks: environmental monitoring, illegal activity detection, cloud-based continuous monitoring, and an alert and notification system.

### Fire risk detection

The system analyses temperature, humidity, smoke presence and gas concentration spikes. When several of these conditions occur together it classifies the situation as a potential fire risk and raises an alert.

### Illegal logging detection

The sound sensor looks for continuous chainsaw-like noise and the vibration sensor looks for repeated impacts such as axe strikes. When thresholds are exceeded, the activity is flagged as suspected illegal logging. Prototype testing used simulated chainsaw audio.

### Cloud monitoring

Sensor data is uploaded over Wi-Fi to a cloud dashboard (the design names Blynk, Firebase or ThingSpeak; the included sketch uses ThingSpeak). The dashboard shows temperature and humidity trends, smoke and gas levels, sound and vibration activity, fire risk status and logging indicators.

### SMS alerts

Critical events send an SMS to registered users or authorities with the event type (fire or logging) and its severity. The design includes cooldown logic to prevent alert spamming.

## Hardware

| Component | Purpose |
| --- | --- |
| ESP32 DevKit V1 | Main controller with built-in Wi-Fi for cloud connectivity |
| BME280 | Temperature and humidity, to spot dry and high-risk conditions |
| DSM501A dust sensor | Smoke and dust particles as an early fire indicator |
| MQ-135 gas sensor | CO2 and harmful gases from combustion or pollution |
| KY-037 sound sensor | Abnormal loud noise such as chainsaw operation |
| SW-420 vibration sensor | Repeated physical shocks from axe strikes or intrusion |
| OLED display, 0.96 inch | Live sensor values and alert status on site |
| Siren | Immediate on-site warning |

### Circuit diagram

<img src="docs/circuit-diagram.png" width="760" alt="Wiring diagram connecting the ESP32 to the BME280, DSM501A, MQ-135, KY-037, SW-420, OLED display and siren." />

## Software stack

Arduino IDE for ESP32 programming, embedded C/C++, Wi-Fi and HTTP communication, threshold-based decision logic, cloud data integration and SMS alert triggering.

## Green IT impact

- Early fire detection reduces carbon emissions
- Helps prevent tree loss and deforestation
- Low-power IoT design supports sustainability
- Protects natural carbon sinks

## Applications

Forest fire prevention, illegal logging detection, smart plantation monitoring, environmental conservation projects and disaster management.

## Future enhancements

- GPS-based location alerts
- Solar-powered operation
- AI-based fire and activity prediction
- Mobile app integration
- Government and forest department dashboards

## Run the firmware

The sketch is at [`firmware/SmartGreenZoneGuardian`](firmware/SmartGreenZoneGuardian/SmartGreenZoneGuardian.ino).

1. In Arduino IDE, install the Espressif ESP32 board package and the Adafruit BME280, Adafruit GFX and Adafruit SSD1306 libraries.
2. Replace the placeholder values for Wi-Fi, ThingSpeak and Twilio near the top of the sketch with your own. Never commit real credentials.
3. Check the pin assignments against your wiring and the circuit diagram: MQ-135 on GPIO 34, sound on 35, dust on 32, vibration on 26, siren on 14, with the BME280 (address 0x76) and OLED (address 0x3C) on I2C.
4. Select ESP32 Dev Module, upload, and open the serial monitor at 9600 baud.

Notes on the current sketch: fire is flagged when gas exceeds its threshold together with high temperature or dust, and logging is flagged when sound or vibration crosses its threshold. Each SMS is sent once per event and re-arms when the condition clears, rather than on a timed cooldown. A warning marks a pattern for follow-up, since dust, machinery and ordinary activity can also trigger these sensors. Thresholds were not calibrated for field conditions.

## Project files

| File | Contents |
| --- | --- |
| [Project report (PDF)](docs/Smart-Green-Zone-Guardian-project-report.pdf) | Full write-up of the project |
| [Circuit diagram](docs/circuit-diagram.png) | Wiring of all components |
| [Firmware](firmware/SmartGreenZoneGuardian/SmartGreenZoneGuardian.ino) | ESP32 sketch |
| [Original archive](Smart-Green-Zone-Guardian-main.zip) | The earlier ZIP of the project, kept unchanged |
