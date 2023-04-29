## The High Payload Drone Project

### Frame Selection
The objective of this project is to construct a drone capable of carrying a substantial payload. To accomplish this, a high thrust level must be generated, preferably through the use of larger propellers spinning at a slower speed. The ZD850mm frame, an 850mm frame, was chosen for this purpose.

### Motor Selection
Based on simulation data, DJI 4114 400kv motors with 1555 propellers were selected. These motors can produce around 2.5kg of thrust each, which is adequate for carrying a heavy payload. Six motors were obtained from China at $25 each, rather than purchasing them from DJI for nearly $200.

#### Motor Specifications:
- KV: 400
- Configuration: 24N22P
- Shaft Diameter: 5mm
- Motor Dimension (Dia. x Len): Φ46 x 35
- Weight: 150g
- Idle current (10) @ 10V: 0.5A
- Number of Cells (LiPo): 4-8S
- Max Continuous Current (A) 180S: 30A
- Max Continuous Power (W) 180S: 950W
- Max. Efficiency Current (6-15A): >85%
- Internal Resistance: 62mΩ

### Battery Construction
A custom battery was built using Molicel P26A Li-Ion cells, which have a high discharge current of 35 amps per parallel—significantly higher than typical 18650 cells. The battery is composed of 6s 8p, for a total of 56 cells, and includes a built-in BMS for managing power to and from the drone, simplifying the self-charging process.

### eCalc Simulation
![Gauges](https://github.com/harryPrendergast0/uav/blob/main/Ecal%20Gauge.png)

#### Load Gauge:
With a 10.4 rating, the Molicel battery is well within its load capacity.

#### Hover Flight Time:
At 43.2 minutes, the hover flight time exceeds the project requirements.

#### Electric Power:
Although 801 watts is on the higher end, it represents the maximum power and will not be maintained for extended periods since the required hover power is only 98 watts.

### Progress Update: April 2, 2023
The drone is now in a flyable state, with all tuning, both manual and autotune, completed. The drone's large size posed some challenges during autotune, but manual tuning resolved the issue. RTL functions have been tested and are working reliably, suggesting that fully autonomous functions should also be operational.

![Drone Flying](https://github.com/harryPrendergast0/uav/blob/main/photos/Drone%20flying.jpg)

### Progress Update: April 28, 2023
A temporary 5.8 GHz VTX has been installed to transmit live video data to FPV goggles, providing the operator with a live view of the drone during its autonomous flight. A GoPro camera has also been attached for onboard video recording.

![Aerial View House](https://github.com/harryPrendergast0/uav/blob/main/photos/Areial%20view%20house.jpg)

A digital video transmission system is being considered for live broadcasting of higher-definition footage. Additionally, a Raspberry Pi Model 4B 4GB and a 13MP 16mm camera have been purchased for use with OpenCV and image capture.

A larger, higher-capacity battery is being constructed, consisting of 48 cells, 6 in series, and 8 in parallel, with an expected total capacity of 20,000mAh and a usable capacity of 17,000mAh. This new battery is anticipated to provide a significantly longer flight time and a higher thrust-to-weight ratio than the current battery, with an estimated hover flight time of approximately 45 minutes.

Testing has begun with OpenCV software to enable the drone to identify a landing pad and send commands to maneuver the drone for landing. The high-definition Raspberry Pi camera is expected to improve the range of identification. This approach appears promising so far, with the new camera potentially enhancing the drone's landing capabilities.

### Future Work
The project will continue to evolve as improvements and modifications are made. Potential enhancements include the integration of a digital video transmission system for better live video quality and further experimentation with OpenCV for improved landing accuracy and additional autonomous features.

As the drone's capabilities expand, it may find applications in various industries, such as aerial photography, mapping, search and rescue, and package delivery. By continuing to refine the design and performance, the high payload drone project aims to contribute to the advancement of drone technology and its practical uses.