---
{"dg-publish":true,"permalink":"/studies/physics/notes/wave-motion-and-optics/","dg-note-properties":{}}
---

**Outline:**
- Intro to Wave Motion
- Types of Waves
- Wave Characteristics
- Wave Types
- Wave Propogation
- Wave Reflection/Refraction
- Superpositions
- Interference

# Waves
A wave is a propagating disturbance of some physical quantity (displacement, pressure, field strength) that transports energy and momentum without net transport of the medium. Energy travels through a medium without moving it. Each element of the medium oscillates about its equilibrium position, while the pattern travels.
A disturbance that travels without changing shape at speed $v$ along $+x$ is a function of $x-vt$
$$
y(x,t)=f(x-vt)
$$
## Wave Types
**By Medium:**
- Mechanical Waves
- Electromagnetic Waves
- Matter Waves
**By Oscillation direction:**
- *Transverse:* Displacement is perpendicular to propagation.
- *Longitudinal:* Displacement is parallel to propagation.
## Wave Characteristics
The harmonic traveling wave (moving in $+x$) is:
$$
y=(x,t)=A\sin(kx-\omega t+\phi)
$$
**Where:**
- $A$ is the wave peak Amplitude
- $x,t$: position along the propagation direction
- $k$ is the wave number
	- $k=\frac{2\pi}{\lambda}$
- $\phi$ is phase constant, fixing $y$ at $x=0,t=0$
- $\lambda$ is the wavelength, the distance over which the wave pattern repeats
- $T$ is the period, the time for one oscillation
	- $T=\frac{1}{f}$
- $\omega$ is the angular frequency, normal frequency in degrees converted to radians
	- $\omega=2\pi f$
- $v$ is wave speed
	- $k~dx-\omega~dt=0,~~v=\frac{dx}{dt}=\frac{\omega}{k}=f\lambda$ 
# Wave Functions
## Wave Speed & Energy
The speed a wave travels along a medium is dependent on the medium itself:
$$
v_{string}=\sqrt{ \frac{F_{T}}{\mu} }~~v_{fluid}=\sqrt{ \frac{B}{\rho} }~~,v_{ideal~gas}=\sqrt{ \frac{\gamma R \Theta}{M} }~~, v_{EM}=\frac{c}{n}
$$
The time-averaged power carried by a sin wave on a string is:
$$
P_{avg}=\frac{1}{2}\mu v\omega^2A^2
$$
The intensity of a wave’s oscillation on a string is its power per unit area:
$$
I=\frac{P}{4\pi r^2}
$$
## Reflection & Refraction
When a wave meets a boundary between two media, part is reflected and part is refracted. The frequency of the wave is unchanged but it’s wavelength (and therefore speed) do change.
$$
\lambda_{2}=\lambda_{1}\frac{v_{2}}{v_{1}}
$$
Both wavelength and speed change proportionally to one another.

For a wave traveling from one string to another the impedance is defined ($Z=\sqrt{ F_{T}\mu }$).

## Superposition & Interference
When two waves overlap, the resultant displacement is the algebraic sum of the individual components. For two waves of equal amplitude and frequency, with phase difference of $\delta$:
$$
y=A\sin(kx-\omega t)+A\sin(kx-\omega t+\delta)=2A\cos \frac{\delta}{2}\sin\left( kx-\omega t+\frac{\delta}{2} \right)
$$
