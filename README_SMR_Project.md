===================================================

&nbsp;          **SMALL MODULAR REACTOR (SMR) PROJECT**

           **Nuclear Power Plant Simulation**

===================================================



**PROJECT OVERVIEW:**



&nbsp;		A complete Simulink model of a 100 MW Small Modular Reactor connected to the electrical grid with real-time monitoring.





**TECHNICAL SPECIFICATIONS:**



* **Reactor Type:** Small Modular Reactor (SMR)
* **Thermal Power:** 300 MW
* **Electrical Output:** 100 MW
* **Grid Voltage:** 25 kV
* **Frequency:** 60 Hz
* **Operation:** 24/7 continuous



**MODEL COMPONENTS:**

**1. REACTOR CORE**

* &nbsp;   3-phase power source (25 kV)
* &nbsp;   Phase A, B, C voltage generation
* &nbsp;   Amplitude: 20,408 V peak
* &nbsp;   Frequency: 60 Hz



**2. TURBINE-GENERATOR SYSTEM**

* &nbsp;   Steam turbine dynamics
* &nbsp;   Synchronous generator
* &nbsp;   Power conversion: 100 MW output



**3. GRID CONNECTION**

* &nbsp;   100 MW grid load
* &nbsp;   Daily load profile simulation
* &nbsp;   Power balance monitoring



**4. MONITORING SYSTEM**

* &nbsp;   Real-time power gauge (0-150 MW)
* &nbsp;   3-phase voltage gauges
* &nbsp;   Power balance display
* &nbsp;   Voltage value displays



**SIMULATION CAPABILITIES:**

* &nbsp;Real-time operation monitoring
* &nbsp;24-hour continuous simulation
* &nbsp;Load following capability
* &nbsp;Performance data logging



**FILES INCLUDED:**

1. SMR\_Nuclear\_Plant.slx      - Main Simulink model
2. README\_SMR\_Project.txt     - This file
3. SMR\_Parameters.mat         - System parameters (if created)
4. SMR\_Daily\_Load\_Profile.png - Daily Load System Graph (image)
5. smr\_parameters.mat         - SMR Plant Parameters
6. SMR\_Performance\_Graphs.fig - Performance Graphs 
7. SMR\_Performance\_Graphs.png - Performace Grapghs combined (image)
8. README\_SMR\_Project.txt     - Documentation



**HOW TO USE:**

-----------

1\. Open SMR\_Nuclear\_Plant.slx in MATLAB/Simulink

2\. Press Ctrl+T to run simulation

3\. Monitor gauges for real-time performance

4\. Adjust simulation time for 24-hour operation



**PERFORMANCE METRICS:**

* &nbsp;Generated Power: ~100.26 MW
* &nbsp;Grid Demand: 80-120 MW (daily variation)
* &nbsp;Voltage Regulation: ±25 kV
* &nbsp;Frequency Stability: 60 Hz ± 0.1 Hz



**TOOLBOXES REQUIRED:**

* &nbsp;Simulink
* &nbsp;Simscape (optional for advanced features)



**AUTHOR:**

------

Created using MATLAB/Simulink

Date: 05-Feb-2026



===================================================



