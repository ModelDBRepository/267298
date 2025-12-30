# Acetylcholine Modulation of Potassium Channels – Physiological Significance

This repository contains a computational model of acetylcholine (ACh) effects on dendritic NMDA spikes in CA3 pyramidal neurons. A key mechanism simulated here is the **inhibition of potassium channels** by muscarinic acetylcholine receptors.

## Potassium Channels Targeted
The model includes four potassium channel types whose conductances are modulated by ACh:

- **KA (A‑type)**: Rapidly inactivating K+ current that regulates action potential timing and dendritic excitability.
- **KM (M‑type)**: Voltage‑dependent K+ current activated near threshold, important for spike‑frequency adaptation.
- **KCa (Calcium‑activated K+ channels)**: Link intracellular Ca²⁺ to membrane hyperpolarization.
- **Kir (Inward‑rectifier K+ channels)**: Set resting membrane potential and input resistance.

## Cholinergic Signaling Pathway
1. **Acetylcholine release** from cholinergic terminals (e.g., medial septum) activates **muscarinic receptors** (mainly M1/M3) on hippocampal neurons.
2. Receptor activation triggers **Gq/11‑PLC‑IP₃‑DAG** signaling, leading to:
   - Inhibition of voltage‑gated K+ channels (KA, KM) via phosphorylation/direct modulation.
   - Reduction of calcium‑activated K+ currents.
   - Suppression of inward‑rectifier K+ channels.
3. The net effect is a **decrease in outward K+ conductance**, which:
   - Increases membrane input resistance.
   - Enhances temporal summation of synaptic inputs.
   - Promotes **NMDA receptor‑mediated dendritic spikes** by relieving the Mg²⁺ block at depolarized potentials.

## Functional Consequences
- **Enhanced synaptic plasticity**: By boosting NMDA‑spike generation, ACh facilitates the induction of long‑term potentiation (LTP).
- **Theta‑gamma coupling**: Cholinergic modulation of KA/KM channels helps coordinate hippocampal network oscillations.
- **Attention & learning**: This mechanism is thought to underlie the role of ACh in attention, memory encoding, and pattern separation.

## Relevance to the Model
In the present simulations, the parameter `ka_ach_block` (and analogous block factors for KM, KCa, Kir) scales the conductance of each potassium channel when the “ACh” condition is selected. Setting these factors < 1.0 mimics the muscarinic suppression of K+ currents, leading to the larger dendritic NMDA spikes observed in the paper.

## Further Reading
- Humphries, R., Mellor, J.R., O’Donnell, C. (2021). *Acetylcholine Boosts Dendritic NMDA Spikes in a CA3 Pyramidal Neuron Model*. Neuroscience.
- Nicoll, R.A. (1985). The septo‑hippocampal projection: a model cholinergic pathway. *Trends in Neurosciences*.
- Brown, D.A. (2010). Muscarinic acetylcholine receptors (mAChRs) in the nervous system: some functions and mechanisms. *Journal of Molecular Neuroscience*.

---
*This note was added as a community contribution to highlight the physiological context of the computational model.*