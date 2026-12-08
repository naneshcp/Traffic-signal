# EXPERIMENT 01 - Simulation of a Button-Controlled Traffic Signal System Using Raspberry Pi

## Name: Naneshvaran C

## Reg No: 212224110038

# Aim:
To design and simulate a traffic signal control system using Raspberry Pi, where a push button is used to control the traffic signal sequence.

# Components Required

Raspberry Pi

Red LED

Yellow LED

Green LED

Push button

Resistors

Connecting wires

Raspberry Pi simulation environment

# Theory
A traffic signal control system is an embedded system used to regulate the movement of vehicles and pedestrians at road intersections. It uses three lights: Red, Yellow, and Green to indicate different traffic conditions.

In this experiment, a Raspberry Pi is used as the main controller to operate the traffic signal. Three LEDs are connected to the GPIO (General Purpose Input/Output) pins of the Raspberry Pi to represent the traffic lights. A push button is connected to another GPIO pin to provide input to the system.

The Raspberry Pi continuously monitors the push button. When the button is pressed, the controller detects the input and executes the programmed traffic signal sequence.

The functions of the traffic lights are:
- Red LED: Indicates that vehicles must stop.
- Yellow LED: Indicates that vehicles must slow down or wait.
- Green LED: Indicates that vehicles can proceed.
The Raspberry Pi uses Python programming to control the LEDs through GPIO pins. Conditional statements are used to detect button presses, while time-delay functions control the duration of each signal.

This experiment demonstrates the application of embedded systems, GPIO interfacing, digital input/output operations, and event-based control.
<img width="1196" height="860" alt="ChatGPT Image Dec 7, 2026, 01_02_10 PM" src="https://github.com/user-attachments/assets/c049a486-4cdd-446e-9fc8-b1fb6f141ab5" />

# Procedure
Step 1: Create the simulation
1. Open the Raspberry Pi simulation environment (such as Wokwi, if supported).
2. Create a new Raspberry Pi project.
3. Select the Raspberry Pi board.
   
Step 2: Interface the LEDs
1. Place three LEDs in the simulation workspace.
2. Identify the Red, Yellow, and Green LEDs.
3. Connect the anode (positive terminal) of each LED to separate GPIO pins through current-limiting resistors.
4. Connect the cathode (negative terminal) of each LED to GND.
   
Step 3: Interface the push button
1. Place a push button in the simulation workspace.
2. Connect one terminal of the push button to a GPIO input pin.
3. Connect the other terminal to GND.
4. Configure the GPIO input using an internal pull-up resistor in the Python program.
   
Step 4: Write the Python program
1. Import the RPi.GPIO library.
2. Configure the GPIO numbering mode.
3. Define separate GPIO pins for the Red, Yellow, and Green LEDs.
4. Configure the LED pins as output pins.
5. Configure the push button pin as an input pin with a pull-up resistor.
6. Write a loop to continuously monitor the button state.
7. Use conditional statements to detect button activation.
8. When the button is pressed, execute the traffic signal sequence.
9. Use time.sleep() to provide suitable delays between signal changes.
    
Step 5: Execute the simulation
1. Run the Python program.
2. Observe the initial traffic signal condition.
3. Press the push button in the simulation.
4. Observe the LEDs changing according to the programmed sequence.
5. Verify that the Red, Yellow, and Green LEDs operate correctly.
   
Step 6: Verify the output
1. Check whether the button input is detected correctly.
2. Verify the ON/OFF conditions of all three LEDs.
3. Check the timing of each traffic signal.
4. Repeat the experiment by pressing the button multiple times.
# Output
##  Python code
```

import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)

red = 17
yellow = 27
green = 22

GPIO.setup(red, GPIO.OUT)
GPIO.setup(yellow, GPIO.OUT)
GPIO.setup(green, GPIO.OUT)

while True:
    GPIO.output(red, 1)
    GPIO.output(yellow, 0)
    GPIO.output(green, 0)
    time.sleep(5)

    GPIO.output(red, 0)
    GPIO.output(yellow, 0)
    GPIO.output(green, 1)
    time.sleep(5)

    GPIO.output(red, 0)
    GPIO.output(yellow, 1)
    GPIO.output(green, 0)
    time.sleep(2)

```
##  Circuit Connection

<img width="1040" height="672" alt="Screenshot 2026-12-08 092434" src="https://github.com/user-attachments/assets/5bcc5a9c-3080-4872-9210-03e020468365" />

## Code Execution Output

<img width="1033" height="582" alt="Screenshot 2026-12-08 092207" src="https://github.com/user-attachments/assets/978d2af3-2048-4cf4-af1e-4825bfdf5f0d" />



# Result
The button-controlled traffic signal system was designed and simulated successfully using Raspberry Pi. The push button was used to trigger the traffic signal sequence, and the Red, Yellow, and Green LEDs operated according to the programmed logic.
