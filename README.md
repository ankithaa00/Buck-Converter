A Buck Converter is a type of power electronics circuit that steps down a high DC voltage to a lower DC voltage efficiently. In this project, I designed and simulated a functional Buck Converter in Simulink.
The circuit takes a constant DC input and uses high-speed switching to produce a stable, lower output voltage.

How it Works
Switching: A MOSFET switch turns on and off 10,000 times per second (10 kHz).
Energy Storage: When the switch is on, energy is stored in the Inductor.
Filtering: A Capacitor and Inductor work together as a filter to smooth out the pulses into a steady DC line.
Control: I used a 50% Duty Cycle (meaning the switch is on half the time), which resulted in an output voltage roughly half of the input.

Key Features
Pulse Width Modulation (PWM): Used a Pulse Generator to control the MOSFET gate.
Steady-State Stability: Verified that the circuit settles into a clean, flat DC output after approximately 0.05 seconds.
