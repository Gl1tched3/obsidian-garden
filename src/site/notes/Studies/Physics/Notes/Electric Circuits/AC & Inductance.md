---
{"dg-publish":true,"permalink":"/studies/physics/notes/electric-circuits/ac-and-inductance/","dg-note-properties":{}}
---

# Alternating Current
An AC source varies sinusoidally with time. This means that the specific voltage or current at any time is changing following the pattern of a sin graph.
$$
v_{t}=V_{0}\sin(\omega t),~~~~~\omega=2\pi f
$$
Where:
- $v_{t}$ is the Voltage at any given time
- $V_{0}$ is the peak amplitude of the voltage
- $\omega$ is angular frequency, this is standard frequency in hertz converted to radians
## RMS
The RMS *(Root Means Square)* value gives a simple approximation of the average voltage or current for any AC circuit. It is the AC equivalent of a DC value.

The RMS value is what is used when calculating simple voltage drops, power and electrical energy across devices.
$$
V_{I}=\frac{V_{0}}{\sqrt{ 2 }} ~~~~I_{I}=\frac{I_{0}}{\sqrt{ 2 }}
$$


Where:
- $V_{0}$ is the peak voltage
- $I_{0}$ is the peak current
- $V_{I}$ is the RMS voltage
- $I_{I}$ is the RMS current
## Power
To find average power dissipated in a resistor in series in an AC circuit, this formula is used:
$$
P=I^2R=V_{rms}I_{rms}\cos \varphi
$$
# Inductance in AC
An inductor is a circuit component designed to store energy in a magnetic field when current flows through it. It opposes changes in current by inducing a back emf.
Inductance $L$ is the measure of this device’s ability. The flux linkage produced per unit current.
$$\Phi = L\,i \quad\Rightarrow\quad v_L = L\frac{di}{dt}$$
Its unit is the Henry (H), $1H=1\frac{Vs}{A}$ 
Energy stored in a solenoid’s magnetic field:
$$
U_{L}=\frac{1}{2}Li^2
$$
For a long solenoid:
$$
L=\frac{\mu_{0}N^2A}{l}
$$
Where:
- $L$ is inductance in **Henrys**
- $\mu_{0}$ is the permeability of free space
- $N$ is the number of turns of the solenoid
- $A$ is the area of the solenoid
- $l$ is the solenoid’s length

For an inductor in AC:
$$
i=I_{0}\sin(\omega t)
\\   v_{L}=\omega LI_{0}\cos(\omega t)~~=~~ \omega LI_{0}\sin\left( \omega t+\frac{\pi}{2} \right)
$$
**Voltage leads current by 90 degrees**. The induced voltage opposes the current, causing opposition to be created, this is inductive reactance.
$$
X_{L}=\omega L
$$
Where:
- $X_{L}$ is the inductive reactance
- $L$ is the inductance of the inductor
# Capacitance in AC
A capacitor stores energy in an electric field between its two plates, its charge and voltage are tied together by $C=\frac{q}{v}$. Under AC, the current keeps reversing, so the plates are repeatedly charged and discharged.
Differentiating $q=Cv$:
$$
i=\frac{dq}{dt}=C \frac{dv}{dt}
$$
For an AC in $v=\sin(\omega t)$:
$$
i=\omega CV_{0}\cos(\omega t)~~=~~wCV_{0}\sin\left( \omega t+\frac{\pi}{2} \right)
$$
For reactance in capacitors in AC:
$$
X_{C}=\frac{1}{\omega C}
$$
Where:
- $X_{C}$ is the reactance of a capacitor
- $\omega$ is the angular frequency of the circuit
- $C$ is the capacitance of the capacitor in **Farads**
The inverse of the reactance in inductors.

# Impedance in RLC Circuits
Impedance is the complex combination of induced reactance (*in both inductors and capacitors*) and the general resistance of the circuit. Impedance is the complex number (*containing both real and imaginary values*) representation of both Resistance and Reactance in the form:
$$
Z_{R}=R, ~~~ Z_{L}=j\omega L, ~~~ Z_{C}=-\frac{j}{\omega C}
$$
The representation of total Impedance is:
$$
Z=R+j\left( \omega L-\frac{1}{\omega C} \right) \\ 
|Z|=\sqrt{ R^2+ (X_{L}-X_{C})^2 } ~,~~~ \tan \varphi=\frac{X_{L}-X_{C}}{R} \\
I_{0}=\frac{V_{0}}{|Z|}
$$
Where:
- $Z$ is the total Impedance of the circuit
- $X_{L}$ is the reactance of the inductor
	- The Impedance of this reactance is a positive value $Z_{L}>0$
- $X_{C}$ is the reactance of the capacitor
	- The Impedance of this reactance is a negative value $Z_{C}<0$
- $\varphi$ is the angle of the total Impedance on the Argand Plane from 0
	- If this angle is positive then the reactance of the Inductor is greater than that of the capacitor and vice versa

Where the total reactance is the imaginary difference between the reactance of the Inductor and the reactance of the Capacitor. Impedance functions identically to resistance in series and parallel.

Thus Ohm’s law is generalized to:
$$
V=IZ_{T}
\\ Z_{R}=R,~~~Z_{L}=j\omega L,~~~Z_{C}=\frac{1}{j\omega C}
$$
# Current in Series & Parallel
Ohm’s law has two equivalent forms, and both hold for any element or combination.
$$
V=IZ,~~~I=VY
$$
Where:
- $Y=G+jB$ 
	- $Y$ is admittance.
	- $G=\frac{1}{R}$ the inverse of resistance, conductance.
	- $B=\frac{1}{X}$ the inverse of reactance, suseptance.
## Series
In series, where Current is common to all components, impedances add $X_{T}=X_{L}-X_{C}$.
$$
Z=R+j(X_{L}-X_{C}),~~~~|Z|=\sqrt{ R^2+X^2 }\\
\\
I_{rms}=\frac{V_{rms}}{|Z|},~~~~\tan \varphi=\frac{X_{L}-X_{C}}{R}
$$
## Parallel
In parallel admittance add:
$$
Y=\frac{1}{R}+j\left( \omega C-\frac{1}{\omega L} \right)=G+jB\\
\\
|Y|=\sqrt{ G^2+B^2 },~~~~|Z|=\frac{1}{|Y|}
$$
The current in each branch relates to the branch’s corresponding reactance and resistance.
- Current in Resistive Branch $I_{R}=\frac{V}{R}$
- Current in Inductive Branch $I_{L}=\frac{V}{X_{L}}$
- Current in Capacitive Branch $I_{C}=\frac{V}{X_{C}}$
Where total current:
$$
I_{Total}=V_{rms}|Y|
$$
# Power in AC
There are three ways to describe power in an AC circuit.
- Active Power $P$ - Average power converted to heat, work or light.
	- $P=VI\cos \phi$
- Reactive Power $Q$ - Peak rate of energy swapping between the source and L or C.
	- $Q=VI\sin \phi$
- Apparent Power $S$ - The total power the supply must provide in volts times amps.
	- $S=VI$
The instantaneous power of an inductive (current lags) AC circuit is:
$$
v=C_{m}\sin \omega t,~~~~i=I_{m}\sin\left( \omega t-\frac{\pi}{2} \right)\\
i=-I_{m}\cos \omega t\\
p=vi=-V_{m}I_{m}\sin \omega t\cos \omega t~~~~~\sin 2\omega t=2\sin \omega t\cos \omega t\\
p=-\frac{1}{2}V_{m}I_{m}\sin 2\omega t
$$
The instantaneous power of a capacitive (current leads) AC circuit is:
$$
v = V_m\sin\omega t, \qquad i = I_m\sin\left(\omega t + \frac{\pi}{2}\right) = I_m\cos\omega t\\
p = vi = V_mI_m\sin\omega t\cos\omega t\\
p = +\tfrac{1}{2}V_mI_m\sin 2\omega t
$$
