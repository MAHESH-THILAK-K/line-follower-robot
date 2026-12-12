# Analog Line Follower Robot

<p align="center">
  <strong>A microcontroller-free robot that detects and follows a white path using analog electronics.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Control-Analog%20Electronics-2563eb?style=for-the-badge" alt="Analog electronics" />
  <img src="https://img.shields.io/badge/Microcontroller-Not%20Required-16a34a?style=for-the-badge" alt="No microcontroller" />
  <img src="https://img.shields.io/badge/Domain-Robotics-f97316?style=for-the-badge" alt="Robotics" />
  <img src="https://img.shields.io/badge/Project-Mini%20Project-64748b?style=for-the-badge" alt="Mini project" />
</p>

## Overview

The **Analog Line Follower Robot** is an autonomous mobile robot designed to follow a high-contrast white line on a black surface. Unlike conventional line-following robots that use a microcontroller and programmed logic, this project uses **analog electronic circuits** to sense the path and control the motors.

Two infrared (IR) sensing channels detect the difference in reflected light from the white path and the black background. The resulting sensor signals are conditioned and compared with an adjustable reference voltage. Transistor-based motor-control circuitry then changes the motion of the left and right DC motors to steer the robot along the line.

This project demonstrates how sensing, signal conditioning, switching and feedback-based motion can be implemented without writing firmware.

## Project Highlights

- **Microcontroller-free operation** — no Arduino, ESP32 or firmware is required.
- **Dual IR sensing** — detects the contrast between the white line and black surface.
- **Analog signal processing** — comparator/op-amp circuitry evaluates sensor outputs.
- **Adjustable sensitivity** — potentiometers allow the detection threshold to be tuned.
- **Differential motor control** — separate left and right DC motors provide steering.
- **Hands-on electronics learning** — demonstrates sensors, analog circuits and motor switching.

## Prototype Preview

<!-- Add your single project photograph at assets/line-follower-robot.jpg and keep this as the only project image in the README. -->
<p align="center">

| Front View | Top / Side View |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/6904483b-98b7-4cdd-81de-f1009163eed3" alt="PIC" width="400"/> | <img src="https://github.com/user-attachments/assets/3a5ae84e-6038-475f-a3fc-bd8128223519" alt="PIC 2" width="400"/> |


</p>

## Hardware Used

| Subsystem | Components / purpose |
|---|---|
| Line detection | IR LEDs with photodiode / phototransistor receivers |
| Signal conditioning | Op-amp comparator stage |
| Threshold adjustment | Potentiometers |
| Motor switching | Transistor-based driver circuitry |
| Switching element | Relay shown in the project block diagram; use according to the implemented circuit |
| Motion | Two DC motors and wheels |
| Mechanical assembly | Robot chassis |
| Power | Battery supply |

> **Note:** The project report describes a 9V battery in its abstract and also discusses a 9–12V supply with a 7805 regulator in the methodology. Confirm the exact supply arrangement used in your final hardware before publishing a specific voltage rating.

## System Working

1. **IR emission:** The IR LEDs illuminate the surface beneath the front of the robot.
2. **Reflection sensing:** The photodiode / phototransistor receivers detect the reflected infrared light. The white path and black background produce different sensor levels.
3. **Signal comparison:** The comparator/op-amp stage compares each sensor signal against a reference set using a potentiometer.
4. **Motor decision:** The resulting control signals operate the transistor-based motor-control circuit.
5. **Steering:** The left and right motors respond differently when the robot moves away from the detected line, steering it back toward the path.

## Test Results

The project report records the following observations from testing on a white-tape track over a matte black surface under normal indoor lighting:

| Test parameter | Recorded result |
|---|---|
| Straight-line speed | 20–30 cm/s |
| Maximum stable speed | Up to 35 cm/s |
| Gentle curve tracking | Curves with radius greater than 30 cm; approximately ±2 cm deviation |
| Sharp-turn performance | Successful in 85% of attempts in the result section |
| Sensor output difference | More than 2V between black and white surfaces, up to 1.5cm ground clearance |
| Current consumption | 180–250mA during straight motion; peak around 450mA during sharp turns |

Performance depends on sensor height, surface contrast, ambient lighting, motor characteristics and potentiometer calibration.

## Applications

- Robotics and electronics laboratories
- Student robotics demonstrations and workshops
- Basic guided material transport along predefined paths
- Educational demonstrations of analog sensing and control
- Introductory automation prototypes

## Limitations

- Requires a clearly visible, high-contrast path.
- Sensor response can be affected by ambient light and sensor height.
- Potentiometer thresholds need manual calibration.
- The basic design is not intended for complex intersections or paths requiring advanced navigation decisions.
- Sharp turns may cause overshoot, depending on track geometry and motor response.

## Getting Started

1. Assemble the sensing, comparator, motor-control and mechanical sections according to your circuit design.
2. Check the polarity and wiring of the IR emitters and receivers.
3. Raise the robot so the sensors are positioned consistently above the track.
4. Adjust the potentiometers until the sensor/comparator outputs clearly distinguish the white path from the black surface.
5. Test the robot on a simple track first, then move on to curved sections.
6. Re-check motor direction and sensor alignment if the robot steers away from the line.

## Project Information

| Detail | Information |
|---|---|
| Project title | Line Follower Robot |
| Course | 23EC353 – Mini Project-I |
| Department | Electronics and Communication Engineering |
| Institution | Mepco Schlenk Engineering College, Sivakasi |
| Academic year | 2025–2026 |
| Report date | November 2025 |

## Team

- **K. Mahesh Thilak**
- **S. Vishnu Bharathi**
- **J. Yogesh alias Padmanaban**

## Future Improvements

- Improve sensor placement and shielding against ambient light.
- Refine the analog control stage for smoother tracking.
- Optimise chassis alignment and motor matching.
- Evaluate performance on tracks with tighter curves and different surface conditions.

## Contributing

Suggestions and improvements are welcome. To contribute, fork this repository, create a branch for your change, and submit a pull request with a clear description of the improvement.

## License

No license is specified in the project report. Add a license file to this repository before describing the project as open source or permitting reuse.

---

<p align="center">
  Built as an Electronics and Communication Engineering mini project to explore practical analog electronics and robotics.
</p>
