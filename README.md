# CS-350 — Emerging Systems Architectures and Technologies

## Project Overview

For my final project, I built a smart thermostat using a Raspberry Pi 4. I connected a temperature sensor, an LCD screen, three buttons, and two LEDs. The thermostat can switch between off, heat, and cool modes, and the buttons let me adjust the temperature setting. It also sends information to a simulated server using UART communication.

## Reflection

### What did you do particularly well?

I think I did a good job putting everything together and getting it to work. This was my first time working with a Raspberry Pi, so seeing all the components working together was a big accomplishment for me.

### Where could you improve?

I could definitely improve at wiring and troubleshooting hardware. Some of the connections were confusing at first, especially making sure the buttons were connected to the correct GPIO pins. I got better at it as I worked through the project.

### What tools and resources are you adding to your support network?

I learned how to use Raspberry Pi, Python, Ubuntu Server, SSH, and GPIO Zero. I also got more comfortable following hardware documentation and testing different components.

### What skills from this project will be useful in the future?

I learned a lot about troubleshooting and how hardware and software work together. I also got experience using state machines and working with I2C and UART communication. I think these skills will help me in future classes and projects.

### How did you make this project maintainable, readable, and adaptable?

I kept the code organized using functions, classes, and comments. Having different functions for the buttons, LEDs, and display made it easier to understand the program and fix problems when something wasn't working.

## Project Artifacts

- [Thermostat.py](Project7/Thermostat.py) controls the thermostat prototype.
- [CS350_Final_Report_Formatted.docx](Project7/CS350_Final_Report_Formatted.docx) compares Raspberry Pi, Microchip, and NXP hardware and recommends an architecture for a production thermostat.
- [ThermostatProjectDiagram.pdf](Project7/ThermostatProjectDiagram.pdf) shows the prototype wiring.

## AI Assistance Acknowledgment

I used ChatGPT to help organize and revise portions of my project documentation, including this journal, and to troubleshoot code. I reviewed the material and tested the final implementation on my Raspberry Pi.
