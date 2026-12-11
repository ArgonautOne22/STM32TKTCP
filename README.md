# STM32 Type-K Thermocouple Evaluation Firmware

This repository contains the code for an Embedded Computing Independent Study project under the WPI ECE Department for B-Term of 2026. It is based on the ECE 2049 sample code used in the namesake class.

The purpose of this project is to provide a platform for testing an analog hardware solution for the WPI Plasma & Nuclear Diagnostic Laboratory. The result is a device that monitors and provides diagnostic tools for the output of type-k thermocouples which are used in the lab, and is used to troubleshoot the analog hardware.

Features include:
- Conversion of output voltage of a purpose-built analog circuit design using the ADC to temperature in Celsius/Fahrenheit.
- A built-in scope to monitor changes in temperature over time.
- Manual calibration ability.
- Sample averaging to smooth out oscillations and small changes over time.
- A platform overall sturdy enough to continue reading input despite disruption by heavy EMI/RF at high frequencies.

This code will be used on the STM32H533 Nucleo Board and the 1.8'' TFT Shield used by the laboratory to narrow down problems with the analog hardware and eventually implement a standalone or built-in device.
