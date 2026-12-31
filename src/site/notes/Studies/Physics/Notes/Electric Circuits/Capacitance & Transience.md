---
{"dg-publish":true,"permalink":"/studies/physics/notes/electric-circuits/capacitance-and-transience/","dg-note-properties":{}}
---

A capacitor is two capacitors separated by an insulator, charge $+Q$ and charge $-Q$ sit on opposite conductors, creating a potential difference between the two as V. The typical Capacitor circuit is a RC circuit, meaning a Resistor-Capacitor circuit with a battery that charges the capacitor and a resistor which discharges it.
Capacitance measures how much charge is stored per volt:
$$
C=\frac{Q}{V}
$$
For a parallel-plate capacitor:


$$C = \frac{\kappa\,\varepsilon_0 A}{d}$$
Where:
- C is Charge per Volt in Farads.
- Q is magnitude of charge in Coulombs.
## Series & Parallel
In Parallel, Capacitance acts like resistance in series:
$$
C_{T}=C_{1}+C_{2}\dots
$$
In Series, Capacitance acts like resistance in Parallel:
$$
\frac{1}{C_{T}}=\frac{1}{C_{1}}+\frac{1}{C_{2}}\dots
$$
## Energy Storage
The total energy which is stored within a capacitor is calculated as:
$$
\frac{1}{2}QV
$$
## Charging & Discharging
### Charging
The time constant, which determines the speed at which a capacitor gains and loses charge is:
$$
\tau=RC
$$
Where:
- R is the resistance of the resistor behind the capacitor
- C is the Charge per Volt being delivered in **Farads**.
When charging a battery (capacitor) the equation of the gaining charge will be:
$$
q(t) = \mathcal{E}C\left(1 - e^{-t/\tau}\right)
$$
Where:
- q is the charge in Coulombs
- $\mathcal E$ is the e.m.f of the battery in Volts
- C is the Capacitance in Farads
- $e$ is Euler’s Constant
- t is time in seconds
- $\tau$ is the time constant, which is:
	- R is Resistance in Ohms
	- C is the Capacitance in Farads
Using this formula means that other properties of the capacitor can be found.
$$
V_{C}=\mathcal E(1-e^{-t/\tau}) ~~~~~~ 
I_{C}=\frac{\mathcal E}{R}(1-e^{-t/\tau})
$$
### Discharging
Discharging a capacitor through a resistor.
$$
q(t)=Q_{0}e^{-t/\tau}
$$
When two capacitors are connected, they will attempt to eliminate the potential difference between them by transferring charge until their voltages are equal to total voltage.