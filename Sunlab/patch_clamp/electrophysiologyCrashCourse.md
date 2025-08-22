<style>
blockquote {
color: #FF79C6 !important;
border-left: 4px solid #FF79C6 !important;
}
</style>

<!-- vim-markdown-toc GFM -->

* [Introduction](#introduction)
    * [Whole-Cell Patch-Clamp Technique](#whole-cell-patch-clamp-technique)
    * [Ion Chanels and the Cell Membrane](#ion-chanels-and-the-cell-membrane)
    * [Inward and Outward Currents](#inward-and-outward-currents)
    * [Cell Voltage](#cell-voltage)
    * [Voltage vs. Current](#voltage-vs-current)
    * [Common Measurements and Units](#common-measurements-and-units)
* [Rt（密封电阻） Passive Properties](#rt密封电阻-passive-properties)
    * [Holding Current (I<sub>h</sub>)](#holding-current-isubhsub)
    * [Membrane Resistance (R<sub>m</sub>)](#membrane-resistance-rsubmsub)
    * [Whole-Cell Capacitance (C<sub>m</sub>)](#whole-cell-capacitance-csubmsub)
    * [Holding Current Density (I<sub>d</sub>)](#holding-current-density-isubdsub)
    * [Access Resistance (R<sub>a</sub>)](#access-resistance-rsubasub)
    * [Voltage-Clamp Time Constant(τ)](#voltage-clamp-time-constant)
* [Ohm's Law](#ohms-law)
    * [Passive Membrane Properties Revisited](#passive-membrane-properties-revisited)
        * [Holding Current (l<sub>h</sub>)](#holding-current-lsubhsub)
        * [Membrane Resistance (R<sub>m</sub>)](#membrane-resistance-rsubmsub-1)
        * [Access Resistance (R<sub>a</sub>)](#access-resistance-rsubasub-1)
        * [Capacitance (C<sub>m</sub>)](#capacitance-csubmsub)
* [Action Potentials](#action-potentials)
* [VC and IC Modes](#vc-and-ic-modes)
    * [Current Clamp Configuration (IC mode)](#current-clamp-configuration-ic-mode)
    * [Voltage Clamp Configuration (VC mode)](#voltage-clamp-configuration-vc-mode)
* [Synaptic Currents](#synaptic-currents)
    * [Synaptic Currents and Potentials](#synaptic-currents-and-potentials)
    * [Pre-Synaptic vs. Post-Synaptic](#pre-synaptic-vs-post-synaptic)
    * [Abbreviations](#abbreviations)
    * [Spontaneous vs. Evoked Synaptic Current](#spontaneous-vs-evoked-synaptic-current)
    * [Synaptic Currents in VC and IC Modes](#synaptic-currents-in-vc-and-ic-modes)
* [How to Patch Clamp Neurons](#how-to-patch-clamp-neurons)
    * [Selecting Quality Neurons](#selecting-quality-neurons)
    * [Managing Pipette Pressure](#managing-pipette-pressure)
    * [Suction](#suction)
    * [Zero Pressure](#zero-pressure)
    * [Steps to Patch a Cell](#steps-to-patch-a-cell)
    * [Approach](#approach)
    * [Seal](#seal)
    * [Step 3: Break](#step-3-break)
* [Common Experiments](#common-experiments)
    * [Membrane Test](#membrane-test)
    * [Repeated Membrane Test](#repeated-membrane-test)
    * [I/V Curves](#iv-curves)
    * [AP Ramp](#ap-ramp)
    * [AP Step](#ap-step)
    * [Spontaneous Synaptic Currents](#spontaneous-synaptic-currents)

<!-- vim-markdown-toc -->

# Introduction

## Whole-Cell Patch-Clamp Technique

Electrical properties of neurons and networks are often studied using **in-vitro brain slice preparations**. Thin slices of living brain tissue (**typically 300 microns thick**) can be sectioned such that many of the neurons inside are unperturbed and the networks they are part of are preserved. Neurons in brain slice preparations can even communicate with each other similar to how they do when they are in a living animal.

Patch-clamp technique can be used to measure the electrical properties of individual neurons in brain slice preparations. Fine glass pipettes can be pulled to a point about one micron in size with a very small hole at the end. Scientists can fill a pipette with an artificial cytoplasm, lower it into a brain slice, and puncture a single neuron. **Since the pipette solution conducts electricity and is continuous with the cytoplasm of the neuron, the electrical properties of the pipette can be measured to infer electrical properties of the cell it is puncturing**. 

The **artificial cytoplasm** (**called pipette solution or internal solution**) contains molecules typically found inside a neuron (**K+, Ca2+, Ca2+ buffer, ATP, GTP, etc.**).

Experiments are performed on brain slices submerged an extracellular solution consisting of oxygenated artificial cerebrospinal fluid (**ACSF**) containing molecules typically found in CSF (**Cl-, Na+, buffering agents, etc.**).

![1](https://swharden.com/patch/img/crash/intro/whole-cell.png) 

> An easy way to remember which ions are inside vs. outside neurons is to recall that **neurons evolved in the ocean**, so the major ions in salt water (**Na+ and Cl-**) are in high concentrations **outside the neuron**. Other ions (**largely K+**) exist at higher concentrations **inside the neuron**.

## Ion Chanels and the Cell Membrane

Patch-clamp recordings measure the electrical difference between intra- and extra- cellular solutions, we really reporting the **electrical properties of the membrane that forms the cell we are puncturing**.

![2](https://swharden.com/patch/img/crash/intro/bilayer.png) 

Resistance. Since cell membranes are largely made of phospholipid bilayers, **cell membranes have a high resistance**. Means **do not readily permit the passage of ions without the help of membrane-embedded proteins that serve as channels for charged molecules (ions)**.

**Large numbers** of **ion channels** little holes in the membrane and permit the flow of particular ions in or out of the neuron, **reducing the membrane resistance while the channels are open**.

**Wide variety** of ion channels, typically vary by **what ions they pass** (influencing excitatory or inhibitory) and **What controls their open state** (**always open, gated by voltage, and/or gated by ligand binding**).

## Inward and Outward Currents

**Current**, The flow of ions.

**Membrane current** the total amount of current flowing through all channels in the neural membrane.

**Excitatory current** positive ions rush into the cell (**inward current**).

**Inhibitory current** positive ions (**cations**) rush out of the cell (**outward current**). 

> eg1. Na+ rushing into a cell produces an inward current and is excitatory (**depolarizing**). <br>
  eg2. Outflow of K+ produces an outward current and is inhibitory (**hyperpolarizing**). 

Gaining a **negative ion (anions)** is roughly equivocal to losing positive ion. 

> eg1. Cl- rushing into a cell **produces an outward current** and is inhibitory (**hyperpolarizing**). <br>
  eg2. Outflow of Cl- is excitatory and produces an inward (excitatory) current.

**Electrophysiologists frequently describe currents as inward or outward** instead of using the terms excitatory/inhibitory or hyperpolarizing/depolarizing.

**What causes an ion to rush in or out of a cell?**

1. The concentration of that ion on each side of the membrane. 
2. The voltage across the membrane.

## Cell Voltage

**Voltage** is a term that refers to the separation of charge between two points. In a neuron, voltage is reported as the separation of charge between the intracellular and extracellular solutions separated by the cell membrane. **Neurons typically have a resting voltage near -70 mV**.

A slight **excitatory current** applied to a neuron resting at **-70 mV may raise its voltage to to -65 mV**. If a **strong enough excitatory current** is applied, or **many small excitatory currents are simultaneously** applied, the **accumulated excitation** may be great enough to push the cell **above its action potential threshold (often near -40 mV)** and result in **an action potential (AP)**. 

> NOTE: The resting voltage of a neuron is typically shown as -70 mV but in practice can be **anywhere from -90 mV to -30 mV**.

> **Why neurons rest negative?** Na+/K+ pumps embedded in the neural membrane pump a large concentration of K+ into the cell, and perpetually-open potassium leak channels (KLEAK) allow it to flow out. The loss of a positive K+ ions produces an outward (inhibitory) current, driving the cell toward negative resting voltages.``

## Voltage vs. Current

**Publications report important findings as changes in current rather than voltage**. Voltage is very important to neural function, and it is the primary factor determining if a neuron will fire or not, but **membrane currents are what control the voltage of a neuron**. How a drug produces subtle shifts in the excitability of a neuron, it is often most desirable to study **how that drug changes membrane currents by modulating the conduction of ion channels**, rather than study the voltage swing that occurs as its downstream effect.

## Common Measurements and Units

**Resistance** is measured in Ohms (Ω). We work with resistances in the megaohm (MΩ) to gigaohm (GΩ) range.

**Voltage** is measured in Volts (V). Neurons operate in the millivolt (mV) range.

**Current** is measured in amperes (A). We work with currents in the picoamp (pA) range.

**Capacitance** is measured in Farads (F). We work with capacitances in the picofarad (pF) range.

Charge is measured in Coulombs (C). Current is the flow of charge, and 1 A = 1 C/sec. When the area under a voltage-clamp curve is measured (Amps × sec), the units are Coulombs (or Femtocoulombs). Note that 1 pA × 1 ms = 1 fC. Conductance (1/R) is often reported in Siemens (S) units. The typical conductance of a single ion channel is in the µS (microSiemens) range.

#Rt（密封电阻） Passive Properties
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

# Action Potentials

Electrophysiology of neuron firing

When the **action potential threshold voltage** is reached, an action potential ensues. Action potentials can occur spontaneously either **because the neuron naturally rests above its threshold** (in which case it fires continuously), or because **excitatory synaptic inputs (EPSPs) raise its voltage above threshold**.

![1](https://swharden.com/patch/img/crash/ap/spontaneous-action-potential.png) 

Action Potentials in Current-Clamp Configuration. Sub-threshold EPSPs are visible in this example. When EPSPs are sufficiently large (or enough EPSPs occur simultaneously), the neuron is depolarized past action potential threshold and an action potential ensues.

Action potentials can be incited by current delivered through the patch pipette. In this case, the current delivered is commonly displayed below the current-clamp recording trace.

![2](https://swharden.com/patch/img/crash/ap/step-aps.png) 

**Excitatory current delivered through the recording pipette evokes action potentials.** One second pulses of excitatory current delivered through the recording pipette (bottom traces) depolarizes this neuron past its AP threshold and results in a continuous train of action potentials (top traces). The **greater the excitatory current delivered, the faster the action potentials fire**. The relationship between **current injection and the resulting frequency of action potentials** is commonly referred to as action potential gain.

# VC and IC Modes

Voltage-clamp and current-clamp whole-cell recording configurations

One of the most fundamental concepts in whole-cell patch-clamp technique is the distinction between **voltage-clamp configuration** and **current-clamp configuration** (often abbreviated **VC** and **IC**).

## Current Clamp Configuration (IC mode)

- IC mode reports the **voltage of the neuron**.
- In IC mode, **the voltage of the neuron can swing up and down** depending on the currents that occur naturally (through ion channels in the membrane) or in response to current delivered through the pipette.
- If enough **positive current** is applied to allow the neuron's voltage to pass the AP threshold voltage, it will begin to fire. The more current is applied, the faster the neuron will fire.
- When no current is applied through the patch pipette (0 pA of applied current), it is **"listening mode"** where it **only records the voltage of the cell as it behaves physiologically**. This is often called **I=0** mode.
- Excitatory and inhibitory currents in IC mode appear as EPSPs and IPSPs.
    > It's because IC gives potential data.
- Inward (excitatory) currents (such as EPSCs) appear as upward deflections in voltage.

## Voltage Clamp Configuration (VC mode)

- VC mode reports the current required to **clamp the voltage at a particular voltage**.
- In VC mode, the neuron's **voltage does not change**.
- Excitatory currents and inhibitory currents in C mode appear EPSCs and IPSCs.
- Inward (excitatory) currents (such as EPSCs) appear as downward deflections in current.
- VC mode is ideal for measuring currents through ion channels of the neural membrane.
- Action potentials will never be observed in VC mode (since VC mode holds the cell at a fixed voltage).

# Synaptic Currents
Electrical changes in a cell resulting from neurotransmitter released by another cell

## Synaptic Currents and Potentials

Excitatory neurotransmitter activates ion channel and allows positive ions to rush into the cell: the inward current produced is excitatory, and the voltage of the cell rises slightly. 

> Inward current eg. Na+ inward, in VC mode show **negative current**, but excitatory and **voltage of the cell rises**.

The result is **a small excitatory synaptic current**.

Patch-clamped neurons can be used to measure spontaneous currents that result from pre-synaptic (upstream) neurons spontaneously firing and releasing neurotransmitter onto the post-synaptic neuron we are recording.

> It means spontaneous EPSC -> sEPSC

## Pre-Synaptic vs. Post-Synaptic

![1](https://swharden.com/patch/img/crash/synaptic-currents/synaptic-neuron.png) 

Pre-synaptic neuron fires an action potential (AP), neurotransmitter is released from the axon terminal. Although this method only directly measures currents in the post-synaptic neuron, **the frequency of post-synaptic currents is related to the frequency of pre-synaptic action potential firing**.

## Abbreviations

**EPSC**: Excitatory post-synaptic current<br>
**IPSC**: Inhibitory post-synaptic current

EPSCs and IPSCs are measured in voltage-clamp configuration

If we allow the voltage of the cell to be influenced by EPSCs and IPSCs, the voltage swings produced by EPSCs and IPSCs are termed EPSP (excitatory post-synaptic potential) and IPSP (inhibitory post-synaptic potential). 

EPSPs and IPSPs are measured in current-clamp configuration.

## Spontaneous vs. Evoked Synaptic Current

Pre-synaptic neuron firing an action potential randomly: 

**sEPSC, sIPSC, sEPSP, and sIPSP**

Pre-synaptic neuron fired an action potential in response to electrical optogenetic excitation: 

**eEPSC, eIPSC, eEPSP, eIPSP**

## Synaptic Currents in VC and IC Modes

|VC|IC|
|-|-|
|![1](https://swharden.com/patch/img/crash/synaptic-currents/synaptic-vc.png)|![2](https://swharden.com/patch/img/crash/synaptic-currents/synaptic-ic.png)|
|current is positive, current outward, positive ion outward -> IPSC<br>current is negative, current inward, positive ion inward -> EPSC|From ohm's Law get EPSP(depolarization) and IPSP(polarization)|

> EPSP -> depolarization, IPSP -> polarization BUT can't get IPSC -> depolarization! If depolarization or not is decided by reversal potential (E<sub>rev</sub>). IPSP can also be polarization (-50mV e.g.) or hyperpolarization(-90mV e.g.).

> The more membrane potential is away from E<sub>rev</sub> the more current will be.

In VC configuration, the trace represents net membrane current. 

**IPSCs are upward deflections representing inhibitory (outward) currents**. **EPSCs are inward deflections representing excitatory (inward) currents**. It is useful to memorize that downward deflections in voltage-clamp configuration represent inward currents and are excitatory.

> VC: IPSCs upward -> inhibitory -> outward; EPSCs inward -> excitatory -> inward.

In current-clamp configuration the trace represents net membrane potential (voltage). 

Spontaneous post-synaptic potentials (EPSPs and IPSPs) are visible. **EPSPs are upward representing excitatory events**, and **IPSPs are downward representing inhibitory events**. This is opposite from voltage-clamp trace, but may be easier to remember if you consider that currents which push the voltage more positive are excitatory.

> EPSC will push voltage to more positive (easier to be depolarization) - vice versa.

# How to Patch Clamp Neurons
Steps for establishing whole-cell patch-clamp configuration with neurons in brain slices

## Selecting Quality Neurons

Quality neurons appear flat and have crisp borders. Smaller shriveled neurons (which often look more 3D than the rest) are typically sick.

![1](https://swharden.com/patch/img/crash/how/dic-neuron.png) 

Examples of good (green) and bad (red) neurons for patching. Using DIC optics (Differential Interference Contrast) and was taken in the CA1 layer of the rat hippocampus.

## Managing Pipette Pressure

Apply positive pressure by blocking the exit path and pressing the plunger.

![2](https://swharden.com/patch/img/crash/how/syringe-1.png) 

## Suction

Before applying suction open the exit path to allow positive pressure to escape. Then block the exit path and lift the plunger slightly.

![3](https://swharden.com/patch/img/crash/how/syringe-2.png) 

## Zero Pressure

Open the exit path to equalize pressure.

![4](https://swharden.com/patch/img/crash/how/syringe-3.png) 

## Steps to Patch a Cell

The borosilicate glass of the patch pipette **will stick to the first lipophilic substance it touches**, so it is critical that the first thing to contact the inside the tip is the membrane of the neuron to be patched.

![5](https://swharden.com/patch/img/crash/how/steps.png) 

## Approach

The goal of this step is to move the pipette near the target cell. **Positive pressure is maintained to continuously eject pipette solution and prevent debris from entering the pipette tip**.

- **Position the pipette**: Set **positive pressure (1-2 psi)** and lock the syringe. Move the pipette as close as possible to the target cell but **leave it several microns above the surface** of the brain slice.

- **Zero the pipette offset**: Click the bath button, press ⏸, and the line should go flat. Now click 🔓 and auto, and the line should be centered at zero. Click the ▶ button and a square shape should appear.

## Seal

The goal of this step is to suck a small piece of membrane into the tip so it forms a tight seal with the glass of the pipette.

- Move the pipette tip into the tissue and observe a pressure wave expanding the tissue around the tip, verifying that your pipette is not clogged.

- Push the pipette tip into the cell until you see a growing dimple expanding indicating that the pipette is pressed into the cell.

![6](https://swharden.com/patch/img/crash/how/patch.gif) 

Quickly release pressure, apply slight suction, click the patch button, and allow the seal to form. A quality seal is marked by the line quickly becoming flat and the reading indicating Rt is >1 GΩ.

![7](https://swharden.com/patch/img/crash/how/memtest-patch.png) 

> **Rt** is called the "Seal resistance" also can be called R<sub>seal</sub>, when Rt reached > 1 GΩ means gigaseal. Now patch will tightly seal.

## Step 3: Break

- After a GΩ seal has been achieved, apply suction until the patch of membrane covering the tip of the pipette ruptures. When this happens the flat line will change to one with two sharp curves.

- If the seal does not easily break, click the zap button a few times to deliver 200 µs pulses while applying continuous suction

> Zap is to break membrane with 200 µs pluses.

- After breaking-in immediately release the pressure to prevent too much of the neuron from being sucked into the pipette

- Click the cell button to evaluate access resistance (Ra). Apply additional suction in short bursts as needed to ensure Ra is as low as possible (typically around 20 MΩ).

![8](https://swharden.com/patch/img/crash/how/memtest-cell.png) 

> Ra low means cell membrane is broken and access resistance means the resistance from inner pipette to cytoplasm Ra around 20 MΩ is optimized.

# Common Experiments

Cells are often identified and categorized by inspecting their passive membrane and action potential firing properties, then drugs are often applied to see how passive properties, firing properties, or synaptic currents (spontaneous, electrically-evoked, or optogenetically evoked) change.

> Passive membrane included Resting membrane potential, Input resistance, Membrane capacitance and Tau (The speed of membrane potential change)

## Membrane Test

The membrane test protocol is a 40 sweep voltage-clamp protocol which rapidly steps between two voltages. From this protocol, many passive membrane properties can be determined: steady state current (I<sub>s</sub>), membrane resistance (R<sub>m</sub>), access resistance (R<sub>a</sub>), and capacitance (C<sub>m</sub>).

> R<sub>a</sub> 是 pipette（电极）内液 + 破膜通道 + 紧贴膜区域之间的串联电阻<br>
$$
\mathrm{R_a = \frac{\Delta V}{I_{peak}}}
$$
因为 C<sub>m</sub>的原因，当突然改变电压，C<sub>m</sub>没有足够的电荷，所以需要暂时提高电流，这时 I<sub>peak</sub> 是流过整个电极内液，破膜通道和紧贴膜区域之间的串联电阻的，所以可以通过以上公司测定。

> 这里也需要注意 I<sub>s</sub> 和 I<sub>h</sub>之间的区别，I<sub>h</sub> 指的是电压改变后某电压下的电流的稳定后的值，而I<sub>s</sub>是细胞保持在某设定电压下所需的电流（**通常在resting 电压**）

>对与C<sub>m</sub>的计算则有 <br>
$$
\mathrm{C_m = \frac{\tau}{R_m}}
$$
其中 $\mathrm{\tau}$ 为降到 $\frac{1}{e}$ 所需要的时间，假设电流从I<sub>0</sub>开始衰减到I<sub>t</sub>则<br>
$$
\mathrm{I_t = I_0 \cdot e^{-t/\tau}} 
$$

![1](https://swharden.com/patch/img/pages/experiments/memtest.png) 

> 右上角的横轴为 ramp 的电压数据点，从 0～1000， 电流记录在纵坐标，而上方曲线为升压，下方为降压。由 $\mathrm{Q = C_m \cdot V}$ 得到
$$
\mathrm{I = \frac{dQ}{dt} = C_m \cdot \frac{dV}{dt}}
$$

> 右下角的横坐标为 sweep number，即独立的突然改变电压实验次数，可以看到计算得到的电容不断上升，这与实验进行过程中，不断吸入细胞膜或者胞浆有关。总体上稳定即可确认 patch seal 较好。

## Repeated Membrane Test

One of the most common experiments records a membrane test repeatedly as a drug is applied, and **passive properties (Ih, Rm, Ra, and Cm) are continuously assessed**. Many advanced experiments (studying spontaneous sIPSC/sEPSCs, I/V ramps, evoked synaptic currents, etc.) include a voltage clamp step at the start of every sweep. A membrane test analysis similar to the one displayed here can be performed on any voltage-clamp sweep with a square pulse voltage step in it, so you will find most voltage-clamp experiments contain this voltage step at the beginning of every sweep.

> 每次实验前总是要重复给一个方波电压跃迁，在施加药物的过程中重复记录膜测试（membrane test），从而持续评估被记录细胞的被动性质。

![2](https://swharden.com/patch/img/pages/experiments/memtest2.png) 

| **参数**                      | **含义**                                         | **单位** | **解读**                                       |
|-------------------------------|--------------------------------------------------|----------|------------------------------------------------|
| **Holding current (Ih)**      | 在 holding 电压（如 -70 mV）下，<br>细胞的稳态电流 | pA       | 如果电流突然剧变<br>，可能是细胞膜状态变化或渗漏   |
| **Membrane resistance (Rm)**  | 膜电阻，反映离子通道关闭程度（越高越“紧闭”）     | MΩ       | 趋势平稳说明细胞稳定。<br>波动可能表示膜通透性变化 |
| **Access resistance (Ra)**    | pipette 与胞内之间的串联电阻，<br>反映通道是否阻塞   | MΩ       | Ra 越高，代表信号质量变差，<br>电流难以注入        |
| **Membrane capacitance (Cm)** | 膜面积的指标，反映膜片大小/细胞状态              | pF       | Cm 增大常见于吸入更多膜，<br>或细胞开始肿胀等情况  |

> 图中红色虚线是药物处理的时间点标记。<br>
中间两条红色虚线之间是施药期（drug application period）<br>
用来观察药物对被动参数是否产生影响

>Ih：药物施加时明显下降（说明细胞 hyperpolarization tendency 加强，或通道被调控）<br>
Rm：逐渐升高，可能是离子通道关闭率上升（例如药物阻断通道）<br>
Ra：保持稳定，说明 patch 质量良好 <br>
Cm：变化不大，说明细胞膜面积大致不变，细胞未明显脱膜或吸入更多胞膜

## I/V Curves

Fast voltage steps is best for revealing fast voltage-dependent current transients (e.g., visualizing an excitatory current due to a hyperpolarization-activated channel). The purpose of voltage ramps is the opposite – minimizing transients to produce the smoothest sweeps ideal for averaging to create an I/V plot.

![3](https://swharden.com/patch/img/pages/experiments/iv.png) 

> 左图中每一次快速的电压改变描述 R<sub>a</sub>，等到电压平稳则为 R<sub>h</sub>，左侧突然改变的电流被称为 Voltage step, 而右侧则描述连续缓慢的 Voltage ramps 改变。

> 简单描述左侧电流的改变，电流变负，代表阳离子内流，发生 EPSC。

## AP Ramp 

There are many properties of action potentials which can be investigated. **Evoke it carefully from a current-clamp ramp** is one of the purest ways to isolate an action potential. Current-clamp steps evoke trains of action potentials, the first action potential of the train is often distorted by the artifact of the current injection step, while the shapes of subsequent action potentials are influenced by the properties of the first.  When a slowly-increasing current-clamp ramp is used to incite action potentials, the first action potential elicited is often most representative of the cell.

Commonly reported AP properties include:

- **Threshold (mV)** - **the voltage at which the AP starts** (usually defined as the point where **its first derivative surpasses a defined upward velocity**). 
- **Rheobase (pA)** – **the current required to incite an AP**. This is the current at the time the threshold is crossed.
- **Repolarization velocity (mV/ms)** - the fastest rate at which the cell repolarizes after an action potential. Large numbers (fast repolarization) are indicative of fast-spiking interneurons.
- **Half-width (ms)** - the width of the AP (in time units). Since APs are triangular shaped (wider at the base than the top), this width is measured **half-way between the base of the AP and its peak** (hence the term half-width).

![4](https://swharden.com/patch/img/pages/experiments/ap-ramp.png) 

> 左上图出现 8.0 ~ 8.1s 之间出现了后超极化（afterhyperpolarization, AHP），发生原因为：<br>
> 1. K⁺外流持续<br>
• 动作电位的复极化主要由电压依赖性钾通道（Kv）开放引起。<br>
• 当膜电位已经回到静息值时，钾通道往往还没完全关上，K⁺继续外流 → 膜内变得更负。
> 2. 其他通道的参与<br>
• 一些缓慢的钾通道（比如 Ca²⁺-激活的K⁺通道，BK/SK channels）会在 AP 后期因钙流入被激活，进一步增强 K⁺ 外流。<br>
• 这也会加深 AHP。
> 3. 膜电容放电惯性<br>
• 膜电位变化不是瞬时的，有一定“惯性”，在复极化过程中可能短暂超调到比静息值更负。

> AHP 的功能为 <br>
• 降低神经元的兴奋性：在 AHP 期间，膜电位更负，离阈值更远，暂时不容易再次触发 AP → 形成不应期的一部分。<br>
• 调节放电频率：**AHP 大小和持续时间影响神经元连续发放的间隔（间歇越长，发放频率越低）**。<br>
• 区分神经元类型：不同神经元的 AHP 波形不同，**可以作为分类特征**。<br>

> 左下图则描述在 Current-clamp 中，随着正电流注入，膜内正电荷增多，当膜电位达到阈值触发动作电位。EPSC幅度越来越小可能因为
>1. 可释放囊泡池（readily releasable pool, RRP）耗竭。
>2. Ca<sup>2+</sup>内流递减。高频刺激会让突触前末端 Ca<sup>2+</sup> 通道失活或者 Ca<sup>2+</sup>缓冲增加，导致后续释放效率下降。
>3. 自抑制反馈。突触前膜上自体受体（如 mGluR、GABA<sub>B</sub>）被激活，会降低递质释放概率。

> 右下图在 
> 1. -60 mV ，速度 $\approx$ 0。代表静息状态，膜电位稳定，变化速度接近 0。
> 2. 0 $\rightarrow$ ～ 400 mV/ms 去极化上升相：Na+ 电压门控通道快速打开，大量 Na+ 内流 $\rightarrow$ 膜电位迅速升高。
> 3. 膜电位在 ～ 0 mV 左右， Na+ 通道开始失活，K+ 通道开始激活。去极化速度开始下降（dV/dt 变小），曲线从上往右下走。
> 4. 后 dV/dt 为负，负极化相 K+ 外流主导，膜电位下降。dV/dt 的负峰值带白哦复极化最快的瞬间。
> 5. 有时候出现 AHP， 曲线会延伸到静息电位一下后再回到 0 速度。
> 去极化相的最大时 $\approx$ Na+ 电流最大时刻；复极化相的最小时 $\approx$ K+ 电流最大时刻。

## AP Step

Injection of excitatory current through the patch pipette can produce action potentials. The plot where AP frequency is plotted against the current applied is called an AP gain curve, and can be used to distinguish different classes of neurons.

![5](https://swharden.com/patch/img/pages/experiments/ap-step.png) 

## Spontaneous Synaptic Currents




