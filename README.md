# NORVI IIOT-AE03 – Hardware Test Example

## Overview

This example demonstrates how to run a full hardware test on the NORVI IIOT-AE03 controller.

The purpose of this example is to show how to:

- Read the status of the 8 digital inputs
- Read the front-panel buttons
- Read the 0–10 V analog input

This example can be used as a starting point for developers building applications with NORVI controllers.

## Product Used

Product: NORVI IIOT-AE03 (ESP32-WROOM-32, 8 digital inputs, 1 × 0–10 V analog input, 3 front-panel buttons)
Platform: Arduino IDE / PlatformIO (ESP32)

[https://norvi.io](https://norvi.io)

## Purpose of This Example

The example demonstrates how to:

- Read the 8 digital inputs (GPIO HIGH = input OFF, GPIO LOW = input ON)
- Read the front-panel button analog value on GPIO 32
- Read the 0–10 V analog input on GPIO 33 (built-in ESP32 ADC)

Naming used in the sketch and on the Serial Monitor:

- D1 to D8 are Digital Input 0 to Digital Input 7 in the datasheet (GPIO 18, 39, 34, 35, 19, 21, 22, 23)
- Analog is Analog Input 0 (A0) in the datasheet (GPIO 33)
- Button is the front-panel button input (GPIO 32), shared by the three buttons

The program runs the following once at start-up:

- Starts the Serial Monitor at 9600 baud
- Configures the 8 digital inputs and the button input

The program then continuously (about once per second):

- Prints the state of D1 to D8 (0 or 1) on one line
- Prints the front-panel button analog value and the analog input value on the next line

All results are shown on the Serial Monitor.

Follow the steps below to run the example:

### 1. Hardware Connections

- Power the controller with 24 V DC.
- Connect the mini USB cable to your computer.
- Connect digital input signals (18–32 V DC, sink or source) to the 8 digital inputs.
- Connect a 0–10 V signal to the analog input.
- Ensure signals are within the supported input range.

### 2. Configure the Program

No additional user configuration is required for this example before upload.

### 3. Upload the Program

- Open the example program in Arduino IDE / PlatformIO
- Select the board **ESP32 Dev Module** and the correct port
- Upload the program to the NORVI controller

### 4. Observe the Serial Monitor

Open the Serial Monitor at **9600 baud**.

When the program runs successfully:

- The digital input states are printed continuously
- The front-panel button value and the analog input value are printed continuously

Example Output:

```
D1: 1	D2: 1	D3: 1	D4: 1	D5: 1	D6: 1	D7: 1	D8: 1
Button: 0	Analog: 0
D1: 1	D2: 1	D3: 1	D4: 1	D5: 1	D6: 1	D7: 1	D8: 1
Button: 0	Analog: 0
```

(Sample values only. For D1 to D8, 1 = OFF and 0 = ON. The button and analog values are raw ADC readings.)

### How to Validate the Example

To verify the example works correctly:

1. Confirm all 8 digital input states show 1 when nothing is connected (the inputs are internally pulled up)
2. Apply a valid signal (18–32 V DC) to each digital input one by one and observe the printed value change from 1 to 0, with the input side LED indicator glowing
3. Apply a voltage between 0 V and 10 V to the analog input and observe the printed analog value change
4. Press each front-panel button, one at a time, and confirm the button value changes

### Device Preparation / Configuration

Before running the example ensure:

- The controller is powered correctly
- Required signals are connected
- Any required configuration is completed

## Required Libraries

No additional libraries are required. The example uses only the Arduino core functions of the ESP32 board package.

## Limitations

- This example is provided for demonstration purposes
- All results are shown on the Serial Monitor only
- The button and analog values are raw ADC readings; the example does not convert the analog value to volts
- The three front-panel buttons share one analog input (GPIO 32), so each button gives a different value

## Safety Notes

- Do not exceed the rated input voltage (digital inputs 32 V DC maximum, analog input 0–10 V range)
- Ensure proper grounding
- Disconnect power before wiring
- Incorrect wiring may damage the controller

Date: 08/12/2026   

Verified By: Kaveesha

## Support

Documentation: [https://norvi.io/docs](https://norvi.io/docs)

User guide: https://norvi.io/docs/norvi-iiot-ae03-user-guide/ 

For additional support or inquiries, contact the NORVI support team ([support@norvi.io](mailto:support@norvi.io)).

Datasheet : https://norvi.io/docs/norvi-iiot-ae03-datasheet/ 

## License

This example is provided for development and educational purposes.

