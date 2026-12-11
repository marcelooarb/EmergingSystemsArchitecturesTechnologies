# CS-350 — Emerging Systems Architectures and Technologies

## Project Overview

For this project, I developed a smart thermostat prototype using a Raspberry Pi 4. The system uses an AHT20 temperature sensor, an LCD, three push buttons, and two LEDs to simulate heating and cooling. The thermostat can switch between off, heat, and cool modes, and the user can adjust the desired temperature using the buttons. It sends the current temperature, setpoint, and operating mode to a simulated server through UART communication.

The goal was to build a working embedded system that combines hardware and software to control a thermostat.

## Reflection

### What did you do particularly well?

I did well connecting the different hardware components and getting them to work together. This was my first time assembling and programming a Raspberry Pi circuit. I was especially happy when I got the temperature sensor, LCD, buttons, and LEDs working together with the state machine. I also successfully tested UART communication between the thermostat and the simulated server.

### Where could you improve?

I could troubleshoot hardware connections more efficiently. Some of the challenges I faced involved wiring components correctly and making sure the GPIO pins matched the Python code. I would also like to add button debouncing and better error handling to make the thermostat more reliable.

### What tools and resources are you adding to your support network?

This course helped me become more comfortable using Raspberry Pi, Python, Ubuntu Server, SSH, GPIO Zero, and hardware documentation. I also gained experience working with I2C and UART communication. These tools and resources will be useful when I work on other embedded systems or IoT projects.

### What skills from this project will be transferable to other projects or coursework?

The most valuable skills I gained were troubleshooting, integrating hardware and software, and understanding how different components communicate. I also learned how to use state machines to manage system behavior. These skills can apply to other programming courses, embedded systems projects, and IoT applications.

### How did you make this project maintainable, readable, and adaptable?

I organized the Python program into functions and classes to separate the thermostat's responsibilities. I used comments and descriptive names to make the code easier to understand. The state machine separates the operating modes, which makes it easier to modify the system or add features later. Keeping the code organized also helped me troubleshoot problems during development.

## Project Artifacts

- [Thermostat.py](Project7/Thermostat.py) controls the thermostat prototype.
- [CS350_Final_Report_Formatted.docx](Project7/CS350_Final_Report_Formatted.docx) compares Raspberry Pi, Microchip, and NXP hardware and recommends an architecture for a production thermostat.
- [ThermostatProjectDiagram.pdf](Project7/ThermostatProjectDiagram.pdf) shows the prototype wiring.

## AI Assistance Acknowledgment

I used ChatGPT to help organize and revise portions of my project documentation, including this journal, and to troubleshoot code. I reviewed the material and tested the final implementation on my Raspberry Pi.
