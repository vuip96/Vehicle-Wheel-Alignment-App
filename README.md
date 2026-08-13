# Vehicle Wheel Alignment Measurement App

A student project developed for **Formula Students Oulu (FSO)** to explore a low-cost way of measuring vehicle wheel alignment using a smartphone and its built-in sensors.

The project resulted in an Android prototype built with **C++**, **Qt** and **Qt Quick/QML**. The application used smartphone sensor data to estimate wheel orientation and display wheel-alignment related values to the user.

> **Note:** The original source code is no longer available. This repository documents the project using the original project report, poster, screenshots and development notes.

## Project background

Formula Students Oulu builds a student-designed race car for Formula Student activities. Wheel alignment is an important part of vehicle setup, but dedicated measurement equipment can be expensive.

The goal of this project was to investigate whether a smartphone could provide a more accessible measurement method by using sensors already available in the device.

The project was completed as an Oulu University of Applied Sciences company/project-based course project by **Mikael Ryynänen and Pete Vuorela**.

## Technologies

- C++
- Qt
- Qt Quick / QML
- Android
- Smartphone sensor APIs
- Accelerometer
- Gyroscope
- Magnetometer / compass

## How the prototype worked

The phone was placed against a wheel so that the application could read its orientation.

The prototype used data from the phone's:

- accelerometer
- gyroscope
- compass / magnetometer

The application combined sensor values with calibration data and presented wheel-related measurements in the UI. The interface contained separate measurement areas for the four wheels and a toe calibration function.

![Final application](screenshots/01-final-application.png)

## Sensor validation and error handling

Not every phone contains the required sensors or exposes them in the same way. The application therefore included error handling for devices where the required sensor data was not available.

![Missing sensors error](screenshots/02-missing-sensors-error.png)

During development, invalid or incomplete measurements could produce values such as `undefined` or `NaN`. These cases were part of the testing and debugging work.

![Sensor data during development](screenshots/03-sensor-data-development.png)

## Testing and challenges

The largest technical challenge was the phone compass / magnetometer.

Measurements were affected by:

- magnetic interference
- phone orientation
- differences between smartphone sensors
- selecting the correct sensor axes
- calibration
- repeatability of measurements

Testing outdoors reduced magnetic interference and improved repeatability compared with indoor measurements.

Multiple phones were also used during testing to identify device-specific differences.

## Development process

Development included sensor-data handling, measurement calculations, UI work, calibration and practical testing.

Project notes also show work on issues such as:

- preventing measurements when the phone was not level enough
- replacing invalid values with clearer user-facing errors
- UI scaling issues
- handling missing X/Y/Z sensor values
- improving QML formatting
- testing measurement limits and edge cases

![Project board](screenshots/04-project-board.png)

## Result

The project produced a functional prototype that could display wheel-alignment related measurements and provided a practical demonstration of using smartphone sensors for vehicle setup.

The project also showed the limitations of using consumer smartphone sensors for this type of measurement. Magnetic interference and device-specific sensor behavior made calibration and repeatability important.

## Future development

Ideas identified during the project included:

- a **3D-printed phone holder** to keep the phone in a repeatable position
- improved calibration
- better handling of device-specific sensor differences
- dedicated external sensors for higher measurement accuracy
- UI improvements
- broader platform support

## Documentation

The original project documentation is in Finnish:

- [Project report (Finnish)](docs/project-report-fi.pdf)
- [Project poster (Finnish)](docs/project-poster-fi.pdf)

## What I learned

The project provided practical experience with:

- C++ and Qt-based application development
- Qt Quick / QML user interfaces
- smartphone sensor data
- calibration and measurement uncertainty
- testing on multiple physical devices
- debugging invalid sensor values
- understanding how environmental conditions affect real-world measurements
- working on a project based on a real Formula Student team need

## Repository status

This repository is a **portfolio reconstruction of an older student project**. The original application source code is no longer available, so the repository focuses on documenting the design, implementation approach, testing, challenges and final prototype.
