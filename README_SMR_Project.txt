===================================================
           SMALL MODULAR REACTOR (SMR) PROJECT
           Nuclear Power Plant Simulation
===================================================

PROJECT OVERVIEW:
-----------------
A complete Simulink model of a 100 MW Small Modular Reactor
connected to the electrical grid with real-time monitoring.

TECHNICAL SPECIFICATIONS:
-------------------------
- Reactor Type: Small Modular Reactor (SMR)
- Thermal Power: 300 MW
- Electrical Output: 100 MW
- Grid Voltage: 25 kV
- Frequency: 60 Hz
- Operation: 24/7 continuous

MODEL COMPONENTS:
-----------------
1. REACTOR CORE
   - 3-phase power source (25 kV)
   - Phase A, B, C voltage generation
   - Amplitude: 20,408 V peak
   - Frequency: 60 Hz

2. TURBINE-GENERATOR SYSTEM
   - Steam turbine dynamics
   - Synchronous generator
   - Power conversion: 100 MW output

3. GRID CONNECTION
   - 100 MW grid load
   - Daily load profile simulation
   - Power balance monitoring

4. MONITORING SYSTEM
   - Real-time power gauge (0-150 MW)
   - 3-phase voltage gauges
   - Power balance display
   - Voltage value displays

SIMULATION CAPABILITIES:
-----------------------
- Real-time operation monitoring
- 24-hour continuous simulation
- Load following capability
- Performance data logging

FILES INCLUDED:
---------------
1. SMR_Nuclear_Plant.slx  - Main Simulink model
2. README_SMR_Project.txt - This file
3. SMR_Parameters.mat     - System parameters (if created)

HOW TO USE:
-----------
1. Open SMR_Nuclear_Plant.slx in MATLAB/Simulink
2. Press Ctrl+T to run simulation
3. Monitor gauges for real-time performance
4. Adjust simulation time for 24-hour operation

PERFORMANCE METRICS:
-------------------
- Generated Power: ~100.26 MW
- Grid Demand: 80-120 MW (daily variation)
- Voltage Regulation: ±25 kV
- Frequency Stability: 60 Hz ± 0.1 Hz

TOOLBOXES REQUIRED:
------------------
- Simulink
- Simscape (optional for advanced features)

AUTHOR:
------
Created using MATLAB/Simulink
Date: 05-Feb-2026

===================================================
