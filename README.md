# Smart Green Zone Guardian

<img src="project-motion.gif" width="920" alt="Sensor readings travel from a leaf to a monitoring station." />

Smart Green Zone Guardian is an ESP32 environmental monitoring project for forests and plantations. Its design brings together two kinds of observations: changes in the air that may indicate fire risk, and sound or vibration that may warrant a check for logging activity.

## How an observation becomes an alert

<img src="workflow.gif" width="920" alt="Smart Green Zone Guardian workflow: Sense, then Evaluate, then Display, then Notify." />

| Input | Role in the monitoring design |
| --- | --- |
| BME280 | Tracks temperature and relative humidity to give smoke readings environmental context. |
| DSM501A and MQ-135 | Monitor airborne particles and changes in gas-sensor response. |
| KY-037 and SW-420 | Measure sound activity and vibration. Repeated events can flag a location for inspection. |
| ESP32, OLED and siren | The controller evaluates readings against thresholds and can surface a local warning. |

The reference design also describes a cloud dashboard for trends and SMS notifications for alerts. A warning identifies a pattern for follow-up. Dust, machinery and ordinary activity can affect these sensors too.

## Open the workshop materials

The project is distributed as a [ZIP archive](Smart-Green-Zone-Guardian-main.zip). Download and extract it before working with the files inside. For the ESP32 setup described in the [reference project](https://github.com/Zameer17/Smart-Green-Zone-Guardian), use the Espressif ESP32 board package in Arduino IDE and match the sensor and OLED libraries to the sketch. Check the sketch's pin assignments against your hardware before uploading it.
