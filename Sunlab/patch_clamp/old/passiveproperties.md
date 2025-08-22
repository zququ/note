
<!-- vim-markdown-toc GFM -->

* [Passive Properties](#passive-properties)
    * [Holding Current (I<sub>h</sub>)](#holding-current-isubhsub)
    * [Membrane Resistance (R<sub>m</sub>)](#membrane-resistance-rsubmsub)
    * [Whole-Cell Capacitance (C<sub>m</sub>)](#whole-cell-capacitance-csubmsub)
    * [Holding Current Density (I<sub>d</sub>)](#holding-current-density-isubdsub)
    * [Access Resistance (R<sub>a</sub>)](#access-resistance-rsubasub)
    * [Voltage-Clamp Time Constant(τ)](#voltage-clamp-time-constant)

<!-- vim-markdown-toc -->
# Passive Properties
Electrical features of a cell membrane that do not require channels to actively open or close.

**The electrical excitability** of a neuron is determined by the nature of its **non-conductive membrane** and **the conductive ion channels embedded within it**.

The **nature of the neural membrane** and **its conductivity** can be described by a few primary passive membrane properties (sometimes called **intrinsic properties**) which **can be measured electrically**. Their measurement useful for classifying neuron phenotypes.

## Holding Current (I<sub>h</sub>)

Clamp the neuron's voltage at a fixed value $\to$ a continuous flow of ions passing through open channels across its membrane. Since the flow of ions is called current, **the flow of ions at a specific holding voltage is termed holding current (I<sub>h</sub>)**. 

**Holding current (I<sub>h</sub>) describes the total current flowing across a neuron’s membrane at a specific membrane voltage (V<sub>m</sub>)**. This graph (with voltage on the horizontal axis and current on the vertical axis) is called an **I/V curve**.

## Membrane Resistance (R<sub>m</sub>) 

**Membrane resistance describes how much the neural membrane resists the flow of ions across it**. Membrane resistance is an indication of **how many ion channels are open** at the time of the measurement. Membrane resistance also determines how large of a voltage change will result from a current input.

## Whole-Cell Capacitance (C<sub>m</sub>)

Capacitance is the amount of electrical charge which can be stored across any insulator. In neurons, the primary factor that determines capacitance is **the size of its insulator** (**how large the cell membrane is**).

## Holding Current Density (I<sub>d</sub>)

Holding current (**the net current through all open channels in a membrane**) can be difficult to compare across cells with vastly different sizes.

In most cases record from cells of approximately the same size, C<sub>m</sub> will not largely influence R<sub>m</sub> or I<sub>h</sub>. When compared I<sub>h</sub> across cells with vasly different sizes, normalizing to cell size may be achieved by dividing  I<sub>h</sub> by C<sub>m</sub>. The resulting term is called current density (I<sub>d</sub>).

## Access Resistance (R<sub>a</sub>)

> 💡**This property describes features of the experimental equipment and not the neuron itself.**

The opening is small enough that it poses some resistance to current, and if the tip gets clogged with debris the resistance will increase a large amount.  The measurement of resistance through the tip is called access resistance (R<sub>a</sub>). May be monitored frequently during long recordings to evaluate the quality of the patch pipette throughout the experiment.

## Voltage-Clamp Time Constant(τ)

> 💡**This property describes features of the experimental equipment and not the neuron itself.**

When voltage-clamp experiments attempt to rapidly step a neuron from one voltage to another, the cell's actual voltage does not change immediately. There is a limitation in how fast the patch-clamp amplifier can move the voltage of the cell, largely determined by access resistance (R<sub>a</sub>) and cell capacitance (C<sub>m</sub>). The rate at which a voltage-clamp amplifier can move the voltage of a cell is described by the time constant tau (τ) which is typically a few milliseconds. The value of τ is approximately C<sub>m</sub>/R<sub>m</sub>.


