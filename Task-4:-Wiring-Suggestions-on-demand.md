# Temperature Sensor Connection Rule-Driven Mechanism

This repository contains the code for a rule-driven mechanism that suggests connecting a temperature sensor's pins to the appropriate pins of an Arduino board. When the user drags and drops the temperature sensor onto a schematic, the system automatically suggests connecting the VCC, GND, and analog output pins of the sensor to the appropriate pins on the Arduino board.

## Features

* Automatic suggestion of appropriate pin connections for temperature sensors
* Rule-driven mechanism for error checking and correction
* Visual feedback for the user, including highlighting of pins and warning messages
* Docker development environment for easy setup and deployment on Windows

## Installation

To use this rule-driven mechanism, we need to have Docker installed on your Windows system. Once you have Docker installed, you can clone this repository and build the Docker image using the provided Dockerfile. To build the image, run the following command from the repository root:

### Copy code
`docker build -t temperature-sensor-rule-driven .`
Once the image is built, we can start a Docker container and open the files in the Arduino IDE using the following command:

### bash
### Copy code
`docker run -it -p 3000:3000 -v %cd%:/app temperature-sensor-rule-driven`
This will start a container and open the files in the Arduino IDE on port 3000. We can then drag and drop a temperature sensor onto the schematic and the system will automatically suggest connecting the appropriate pins. If any errors or incorrect connections are detected, the system will notify the user and suggest appropriate corrections.

## License
This code is released under the MIT License, which allows for free use, modification, and distribution. For more information, see the LICENSE file.

## Credits
This rule-driven mechanism was designed and implemented by Alisha Fatima, as part of an internship project. The code is based on the Arduino platform and uses DTH22 for temperature sensor communication. The Docker development environment was set up by Alisha Fatima.
