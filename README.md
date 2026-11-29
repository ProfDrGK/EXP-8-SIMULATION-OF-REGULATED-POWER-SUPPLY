# EXP-8-SIMULATION-OF-REGULATED-POWER-SUPPLY
AIM

To design and simulate a complete AC to DC power supply using LTspice, consisting of a transformer, bridge rectifier, smoothing capacitor, Zener diode, voltage regulator and load, and to observe the output waveform at each stage. 

SOFTWARE REQUIRED

LTspice

PROCEDURE

1.	Double-click on the LTspice icon and open a new schematic window. 
2.	Pick and place the required components from the library and draw the transformer circuit using AC source, L1L_1, L2L_2 and coupling. 
3.	Run the simulation and observe the transformer secondary output. 
4.	Pick and place four diodes and draw the bridge rectifier circuit. 
5.	Run the simulation to obtain the rectified waveform. 
6.	Place the smoothing capacitor across the rectifier output. 
7.	Run the simulation again to observe the filtered DC waveform. 
8.	Add the Zener diode regulator with a series resistor and connect the load resistor. 
9.	Right-click each component and set the required values. 
10.	Save the file with a suitable name. 
11.	Click Run → Advanced → Transient Analysis and set the stop time, for example 60 ms. 
12.	Click Run and place the probe at each stage to observe: 
•	Transformer output 
•	Rectifier output 
•	Filter output 
•	Regulated output 
•	Load voltage

CIRCUIT DIAGRAM

  <img width="1920" height="1080" alt="Screenshot 2026-11-25 202221" src="https://github.com/user-attachments/assets/06d18ed9-9d95-40dc-8e72-8bd42d5f3ced" />


AC INPUT WAVEFORM

   <img width="1920" height="1080" alt="Screenshot 2026-11-25 200921" src="https://github.com/user-attachments/assets/3a54531b-7150-413d-a5b6-ce8efdf1270e" />

OUTPUT GRAPH
   
SIGNAL OUTPUT – WITHOUT FILTER

   <img width="1920" height="1080" alt="Screenshot 2026-11-25 201630" src="https://github.com/user-attachments/assets/8f339cef-c566-405d-afcf-fd15ff6021da" />

SIGNAL OUTPUT – WITH FILTER

  <img width="1920" height="1080" alt="Screenshot 2026-11-25 201856" src="https://github.com/user-attachments/assets/f8ed8803-0237-4c52-a649-c8e90177e7de" />

STABLE REGULATED DC OUTPUT

   <img width="1920" height="1080" alt="Screenshot 2026-11-25 201917" src="https://github.com/user-attachments/assets/6afe5e5e-8722-45b5-b35e-ccf4f561aef4" />

RESULT

Thus, the regulated power supply was simulated using LTspice. The output waveform at each stage was observed and analysed, and a stable regulated DC output was obtained at the load. 
