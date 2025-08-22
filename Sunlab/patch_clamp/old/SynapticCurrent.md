<style>
blockquote {
color: #FF79C6 !important;
border-left: 4px solid #FF79C6 !important;
}
</style>


<!-- vim-markdown-toc GFM -->

* [Synaptic Currents](#synaptic-currents)
    * [Synaptic Currents and Potentials](#synaptic-currents-and-potentials)
    * [Pre-Synaptic vs. Post-Synaptic](#pre-synaptic-vs-post-synaptic)
    * [Abbreviations](#abbreviations)
    * [Spontaneous vs. Evoked Synaptic Current](#spontaneous-vs-evoked-synaptic-current)
    * [Synaptic Currents in VC and IC Modes](#synaptic-currents-in-vc-and-ic-modes)

<!-- vim-markdown-toc -->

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



