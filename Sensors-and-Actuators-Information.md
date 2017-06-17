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


- FIT-101
- LIT-101
- MV-101
- P-101
- P-102

## P2 - chemical dosing
During this process, the quality of the water (conductivity, pH, ORP) is assessed. 

The conductivity is assessed by measuring NaCl level, the pH by measuring HCl level, and the Oxydation-Reduction Potential (ORP) by measuring the NaOCl level. If the water quality is not within acceptable limits, chemical dosing is performed: necessary quantities of NaCl, HCl and NaOCl are pumped into the water.

![Process 2](https://github.com/laure-delisle/SWaT/blob/master/img/process2.png)

## P3 - ultra-fine filtration
During this process, undesirable materials (diameter > 10 nm) are removed using fine filtration membranes.

![Process 3](https://github.com/laure-delisle/SWaT/blob/master/img/process3.png)



## P4 - dechlorination
During this process, chlorine is destroyed using ultraviolet lamps. The obtained water is sterile.

![Process 4](https://github.com/laure-delisle/SWaT/blob/master/img/process4.png)


## P5 - reverse osmosis
During this process, inorganic impurities (diameter > 0.1 nm) are removed using a reverse-osmosis system. This system combines a charged filtration membrane with pressure applied to the water, to extract the solvant (water) and remove the solute (impurities).

![Process 5](https://github.com/laure-delisle/SWaT/blob/master/img/process5.png)

## P6 - storing for distribution
During this process, the raw water is taken in and stored in a tank.


![Process 6a](https://github.com/laure-delisle/SWaT/blob/master/img/process6a.png)
![Process 6b](https://github.com/laure-delisle/SWaT/blob/master/img/process6b.png)
![Process 6c](https://github.com/laure-delisle/SWaT/blob/master/img/process6c.png)

