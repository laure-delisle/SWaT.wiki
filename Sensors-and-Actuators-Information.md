# Sensors And Actuators

A total of 6 processes is used to transform raw water into drinking water, each composed by sensors and actuators.

## Naming:

Each actuator or sensor is named following the format T-P0N, with:
- T the type of sensor or actuator
- P the number of the process
- N the sensor or actuator number within the process

_Example: P-201 is the pump (P) number 1 in process number 2._

### Processes:
- P1: storing raw water
- P2: chemical dosing
- P3: ultra-fine filtration
- P4: dechlorination
- P5: reverse osmosis
- P6: storing for distribution

### Sensors:

- AIT: analyser
- FIT: flow meter
- LIT: level meter
- PIT: pressure meter
- DPIT: differential pressure meter

### Actuators:

- MV: motorized valve (controlling the )
- P: pump
- UV: dechlorinator using ultraviolet

## P1 - storing raw water
During this process, the raw water is taken in and stored in a tank.

![Process 1](https://github.com/laure-delisle/SWaT/blob/master/img/process1.png)


- FIT-101: measures inflow into raw water tank 
- MV-101: controls water flow into raw water tank
- LIT-101: measures water level of raw water tank
- P-101: pumps water from raw water tank to P2
- P-102: backup for P-101

### Expected behavior
Actuators MV and P have the value 2 when water is flowing, 1 when water is blocked

Flow (FIT-101) is directly linked to the valve (MV-101) state.
- When the valve is open (value = 2), the flow is positive.
- When the valve is closed (value = 1), the flow is null.
![](https://github.com/laure-delisle/SWaT/blob/master/img/valve_flow.png)

Tank level (LIT-101) is linked to the valve (MV-101) state and the pump (P-101) state.
- When the valve and the pump are both open (2, 2) or both closed (1, 1), the level is steady.
- When the valve is open but the pump is closed (2, 1), the level increases as water enters the tank and doesn't leave.
- When the valve is closed but the pump is open (1, 2), the level decreases as no water enters the tank and some leaves.
![](https://github.com/laure-delisle/SWaT/blob/master/img/tank_level.png)


## P2 - chemical dosing
During this process, the quality of the water (conductivity, pH, ORP) is assessed. 

The conductivity is assessed by measuring NaCl level, the pH by measuring HCl level, and the Oxydation-Reduction Potential (ORP) by measuring the NaOCl level. If the water quality is not within acceptable limits, chemical dosing is performed: necessary quantities of NaCl, HCl and NaOCl are pumped into the water.

![Process 2](https://github.com/laure-delisle/SWaT/blob/master/img/process2.png)

- FIT-201: measures inflow from raw water tank
- AIT-201: measures NaCl level (conductivity), the measure is used to adjust P-201 (NaCl pump)
- AIT-202: measures HCl level (pH)
- AIT-203: measures NaOCl level (oxydation-reduction potential)
- P-201: pumps NaCl into water to adjust conductivity
- P-202: backup for P-201
- P-203: pumps HCl into water to adjust pH
- P-204: backup for P-203
- P-205: pumps NaOCl into water to adjust oxydation-reduction potential
- P-206: backup for P-205
- MV-201: controls water flow from P2 into ultra-filtration water tank

## P3 - ultra-fine filtration
During this process, undesirable materials (diameter > 10 nm) are removed using fine filtration membranes. Other inputs are from reverse-osmosis backwash and oxydation-reduction potential NaOCl tank. A sensor (DPIT) measures the differential pressure between those inputs and the regular flow from the ultra-filtration tank. The flow goes through the ultra-filtration membrane, and any extra flow is drained either before (backwash) or after (reject) the membrane. After filtration, water (permeate) is flowing into dechlorination process.

![Process 3](https://github.com/laure-delisle/SWaT/blob/master/img/process3.png)

- LIT-301: measures water level of ultra-filtration water tank
- P-301: pumps water from ultra-filtration water tank to the ultra-filtration process
- P-302: backup for P-401
- FIT-301:  measures inflow from ultra-filtration water tank
- MV-301: controls water flow from backwash pump (P3, P5) and NaOCl dosing pump (P2) into the ultra-filtration water process
- DPIT-301: measures the differential pressure between backwash/NaOCl input flow and regular water flow
- MV-302: controls water flow (permeate) into dechlorination water tank
- MV-303: controls excess water flow before filtration (backwash) into drain
- MV-304: controls excess water flow after filtration (reject) into drain


## P4 - dechlorination
During this process, chlorine is destroyed using ultraviolet lamps. The obtained water is sterile.

![Process 4](https://github.com/laure-delisle/SWaT/blob/master/img/process4.png)

- LIT-401: measures water level of dechlorination water tank
- P-401: pumps water from dechlorination water tank to the dechlorination process
- P-402: backup for P-401
- AIT-401: measures water hardness (Ca2+ and Mg2+)
- FIT-401:  measures inflow from dechlorination water tank
- UV-401: removes chlorine from water using ultra-violet
- AIT-402: measures oxydation-reduction potential, the measure is used to adjust P-203 (HCl pump) and P-205 (NaOCl pump)
- P-403: pumps sodium (softening) / bi-sulphate (hardening) into water to adjust hardness
- P-404: backup for P-403

## P5 - reverse osmosis
During this process, inorganic impurities (diameter > 0.1 nm) are removed using a reverse-osmosis system. This system combines a charged filtration membrane with pressure applied to the water, to extract the solvant (water) and remove the solute (impurities). The quality (pH, oxydation-reduction potential, conductivity) of the water is assessed again, before the water goes through 3 units of reverse-osmosis. Conductivity is tested  a third time after the reverse-osmosis, as this process is supposed to remove charged molecules such as ions.

![Process 5](https://github.com/laure-delisle/SWaT/blob/master/img/process5.png)

- AIT-501: measures HCl level (pH)
- AIT-502: measures NaOCl level (oxydation-reduction potential)
- AIT-503: measures NaCl level (conductivity)
- FIT-501: measures inflow from the dechlorination process
- P-501: pumps water from the dechlorination process and the re-circulation flow (water that has to go through the reverse-osmosis units again) into the reverse-osmosis units
- P-502: backup for P-501
- PIT-501: measures the water pressure before reverse-osmosis units
- PIT-502: measures the water pressure after reverse-osmosis units #1 and #2 (permeate)
- PIT-501: measures the water pressure after reverse-osmosis unit #3 (re-circulation/drain/backwash)
- AIT-504: measures NaCl level (conductivity) after reverse-osmosis
- FIT-502: measures permeate outflow to reverse-osmosis permeate water tank
- FIT-503: measures re-circulation/drain/backwash outflow
- FIT-504: measures re-circulation outflow

## P6 - storing for distribution
During this process, the raw water is supposed to be stored in a tank for distribution. In this model of Singapore University, the water is actually reused and therefore pumped to the raw water tank.

![Process 6a](https://github.com/laure-delisle/SWaT/blob/master/img/process6a.png)

- P-601: pumps the water from the reverse-osmosis permeate water tank into the raw water tank

The final process is also taking care of pumping water from the backwash tank to the backwash process, as well as pumping chemical and reverse-osmosis residuals to a cleaning process (ultra-filtration + reverse-osmosis).

![Process 6b](https://github.com/laure-delisle/SWaT/blob/master/img/process6b.png)

- P-602: pumps the water from the ultra-filtration backwash tank into the ultra-filtration backwash process (P3)

![Process 6c](https://github.com/laure-delisle/SWaT/blob/master/img/process6c.png)

- P-603: pumps stock chemicals and reverse-osmosis residuals into a cleaning process (ultra-filtration + reverse-osmosis)
