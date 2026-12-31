---
{"dg-publish":true,"permalink":"/studies/physics/notes/electric-circuits/electric-circuits/","tags":["Studies/Physics"],"dg-note-properties":{"tags":["Studies/Physics"]}}
---


<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="/studies/physics/physics/#laws-of-electricity" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">



# Laws of Electricity
## Ohm’s Law
The electric current in a circuit equals the voltage divided by the resistance, the greater the voltage, the greater the current being pushed. Current and resistance however are inversely proportional.
**Ohm’s Law Formula:**
$$
V=IR
$$
**Where:**
- V is Voltage in Volts
- I is Current in Amps
- R is Resistance in $\Omega$
### Voltage
Voltage is the electrical push from a power source which moves electrons around a circuit. It measures the potential energy per unit charge between two points on a circuit. The resistance of a cell itself is not considered when determining the potential difference across its two terminals.
To determine the terminal voltage of a cell (the actual electric potential difference measured between the terminals of a cell.), the internal e.m.f is subtracted from the voltage of the circuit.
**Formula for Terminal Voltage:**
$$
V=\epsilon-I*r
$$
Where:
- V is Terminal Voltage in Volts
- $\epsilon$ is the rated Electromotive Force of the Cell in Volts
- I is the Current flowing in the Circuit in Amps
- r is the Internal Resistance of the Cell in $\Omega$

### Current
Current is the rate at which electrons flow past a certain point in a circuit. Current is determined by however much voltage is being output by the power source in the circuit.
**Formula for Current:**
$$
I=\frac{\Delta Q}{\Delta t}
$$
**Where:**
- I is current in Amps
- Q is electrical charge in Coulombs
- t is time in Seconds
### Resistance
The resistance across a cell

</div></div>

# Types of Circuit Connections
## Series
A current connected in series has only one path where current can flow, current is identical in series connections, however voltage is shared between components. If one component should break or disconnect, then the entire system stops.
###  Voltage Divider
A simple circuit used to turn a large voltage into a smaller output voltage. A setup of two resistors is made and the voltage going into the first ($V_{in}$) is measured. Then a connection is made between them that travels out ($V_{out}$), the size of this voltage depends on the resistance of the second resistor compared to the total resistance of the two.
**Formula for Potential Divider between $R_{1}$ and $R_{2}$  
$$
V_{out}=V_{in}\frac{R_{2}}{R_{1}+R_{2}} \\
V_{out}=V_{in} \frac{R_{n}}{R}
$$


## Parallel
A parallel connection has multiple branches for current to flow, thus current is divided among all branches, voltage however is maintained equal between all the branches. The total resistance of the system decreases as more branches are added. If one component breaks, the rest of the branches continue to function.
**The total voltage of a parallel combination of identical cells is the voltage of a single cell.**
**Resistance in Parallel:**
$$
\frac{1}{R_{Total}}=\frac{1}{R_{1}}+\frac{1}{R_{2}}+\dots
$$
### Current Divider
A simple parallel circuit that splits current into smaller, branch currents. A setup of two resistors in parallel is made and the total Current in the system is measured, the current passing through one specific resistor is found using the opposite resistance as the numerator, an inversion of the potential divider.
**Formula for Current Divider finding Current in $R_{1}$**
$$
I_{1}=I_{T} \frac{R_{2}}{R_{1}+R_{2}}
$$
Where $I_{1}$ is current flowing through the first resistor and $I_{T}$ is the total current in the circuit.
**Formula for Current Divider with more than two resistors:**
$$
I_{X}=I_{T} \frac{R_{Total}}{R_{X}}
$$
Where:
- $R_{Total}$ is the total resistance in parallel found using the previous formula.
- $I_{X}$ is the specific Current of the Resistor.
- $R_{X}$ is the Resistance of the specific Resistor.
# Power, Electrical Energy, Power-Time
## Electrical Energy
The capacity to do work using the electrical potential of charged particles. It can exist as either potential energy stored in a battery or kinetic energy in a moving circuit. Energy is the total capacity to do work. It is the total amount of charge transferred during a certain time frame.
**Formula:**
$$
E=IVt
$$
Where:
- E is Electrical Energy in Joules
- I is Current in Amps
- t is Time in Seconds
Electrical energy can be directly translated to other forms of energy due to conservation of energy, meaning it can directly be transformed into:
- Kinetic Energy as in $\frac{1}{2}mv^2$
- Gravitational Potential Energy as in $mgh$
- Thermal Energy as in $mc\Delta T$
- Work Done as in $F*d$
### Watt-Hour
A watt hour is a unit of energy which measures the amount of electrical work done consumed by a device operating at a level of one watt per hour for the duration of one hour.
**Formula:**
$$
Wh=P*h
$$
$$
Wh=IV*h
$$
Where:
- Wh is Watt Hours
- P is Electrical Power
- h is time in hours
A watt hour is the same as electrical energy, just measured across hours instead of seconds. Exactly one Watt Hour is 3600 Joules’ worth of Electrical Energy.
## Power
Electrical power is the rate at which electrical energy is transferred into another form of energy, if electrical energy is equal to work done then electrical power is the rate at which work is done.
**Formula:**
$$
P=VI
$$
Where:
- P is Power in Watts
- V is Voltage in Volts
- I is Current in Amps
# Kirchhoff’s Laws
## Current Law
The total electrical current entering a junction is equal to the total current leaving the junction. Charge does not build up or dissipate at a junction, thus it can be tracked.
$$
\sum I_{Entering}=\sum I_{Leaving}
$$
## Voltage Law
The algebraic sum of all electrical potential differences around a closed loop or circuit path is equal to zero, all energy gained from voltage sources equals all energy dropped by components. This is true because any charge moving around a circuit must gain as much energy as it loses. 

Identifying the voltages and potential differences in a circuit is done by drawing loops of assumed current about each closed loop of the circuit, then adding or subtracting the voltage values of components based on the direction of approach. The direction of the drawn loop is arbitrary and can be in either direction.
Crossing a battery from its positive will mean subtracting it and from its negative will mean adding it.
$$
\sum V=\sum IR
$$
**In direction of Assumed Current:**
- Battery = +V
- Resistor = -IR
**Opposite Direction of Assumed Current:**
- Battery = -V
- Resistor = +IR
# Resistivity
Where $R_{0}$ is the resistance of a substance at a reference temperature (usually $0\degree$) and $R_{\theta}$ is the resistance at the target temperature.
$$
R_{\theta}=R_{0}[1+\alpha(T-T_{0})]
$$

To find $R$ when dimensions are given:
$$
R=\frac{\rho L}{A}
$$

