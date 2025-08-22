# Ohm's Law
How Membrane Properties Influence Synaptic Currents

An excitatory current passing into a neuron will raise its voltage by an amount dependent on its resistance.

Ohm’s Law states 

$$
\mathrm{V = I \times R}
$$

Ohm's law can be adapted to describe how far a neuron's voltage will swing in response to a current flowing across its membrane:

$$
\mathrm{\Delta V_m = \Delta I \times R_m}
$$

If we consider ΔVm to be an EPSP, and ΔI to be an EPSC, we can see how increasing Rm increases the voltage swing in response to an ESPC.

> EPSP-Excitatory Postsynaptic Potential (mV): 当兴奋性神经递质（如谷氨酸）释放并结合突触后膜上的受体时，会导致钠离子等正电荷内流，使突触后膜去极化（膜电位变得更正），这种电位变化就叫 EPSP。<br>
  EPSC-Excitatory Postsynaptic Current (pA): 突触前释放神经递质后，突触后膜上的离子通道开放，引起电流流动（如钠进入、钾外出），这一电流称为 EPSC。

>💡 Ohm's Law is not used to determine resting voltage (estimated by the Goldman equation). Instead, Ohm's Law is best used to describe **voltage transients**, in response to **current transients** (such as synaptic inputs or current injection).

## Passive Membrane Properties Revisited

### Holding Current (l<sub>h</sub>)

- Indicates **the current required** to clamp a neuron at a **defined (holding) voltage**.
- Relates to the **total amount of current** passing through **all open ion channels** in the neuron.
- Holding current (I<sub>h</sub>) is usually called **steady state current (I<sub>s</sub>)** in the literature.
- Since R<sub>m</sub> varies with voltage (due to the electrostatic gradient of ions and opening/closing of voltage-gated ion channels), I<sub>h</sub> changes with voltage. Therefore, a **current/voltage relationship is often plotted (an I/V curve)**.
- According to Ohm’s Law, I<sub>h</sub> will vary inversely with R<sub>m</sub>. When Rm is very high, small currents can swing the cell by large voltages. Conversely, the same voltage swing takes less current to achieve.

### Membrane Resistance (R<sub>m</sub>)

- Indicates how resistive the neural membrane is to the flow of ions.
- Relates to the number of open channels in the neural membrane (the more open channels, the lower the R<sub>m</sub>)
- Conductance is the inverse of resistance. A membrane with low R<sub>m</sub> has high conductance.
- R<sub>m</sub> varies with voltage (due to the electrostatic gradient of ions and opening/closing of voltage-gated ion channels). If a neuron is said to have a given R<sub>m</sub>, it is often implied that is the R<sub>m</sub> at -70 mV.

### Access Resistance (R<sub>a</sub>)

- Indicates the resistance between the recording pipette and the neuron.
- The primary source of access resistance is the resistance of the narrowest part of the pipette (the tip).
- Experimenters seek to keep R<sub>a</sub> low (discarding all data from cells with R<sub>a</sub> is large or unstable).
- A primary cause of high R<sub>a</sub> is clogging of the recording pipette tip.
- Access resistance (R<sub>a</sub>) is used called series resistance (R<sub>s</sub>) in the literature.

### Capacitance (C<sub>m</sub>)

- Indicates the size of the neural membrane (a good indicator of soma size).
- Large neurons have a high capacitance.
- Neurons of similar size and phenotype are expected to have similar capacitance.

