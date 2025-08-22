<style>
blockquote {
color: #FF79C6 !important;
border-left: 4px solid #FF79C6 !important;
}
</style>

<!-- vim-markdown-toc GFM -->

* [How to Patch Clamp Neurons](#how-to-patch-clamp-neurons)
    * [Selecting Quality Neurons](#selecting-quality-neurons)
    * [Managing Pipette Pressure](#managing-pipette-pressure)
    * [Suction](#suction)
    * [Zero Pressure](#zero-pressure)
    * [Steps to Patch a Cell](#steps-to-patch-a-cell)
    * [Approach](#approach)
    * [Seal](#seal)
    * [Step 3: Break](#step-3-break)

<!-- vim-markdown-toc -->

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


