# Acetylcholine Modulation of Potassium Channels in Cardiac Myocytes

## Overview

Acetylcholine (ACh) is the primary neurotransmitter released by the vagus nerve (parasympathetic nervous system) that modulates cardiac electrophysiology. A key mechanism by which ACh exerts its effects on the heart is through the activation of specific potassium channels, most notably the **G-protein-gated inwardly rectifying potassium channel (GIRK/Kir3.x)**, also referred to as **I_KACh** (acetylcholine-activated potassium current).

This document provides a physiological overview of ACh-mediated potassium channel modulation relevant to the computational model hosted in this repository (ModelDB Accession #267298).

---

## Signaling Pathway

1. **Vagal Stimulation**: Parasympathetic preganglionic fibers release ACh at cardiac ganglia and postganglionic terminals near the sinoatrial (SA) node, atrioventricular (AV) node, and atrial myocytes.

2. **Muscarinic Receptor Activation (M2)**: ACh binds to **M2 muscarinic receptors** on the cardiac myocyte membrane. M2 receptors are G-protein-coupled receptors (GPCRs) coupled to the inhibitory G-protein (G_i/G_o).

3. **G-Protein Dissociation**: Upon receptor activation, the Gα_i and Gβγ subunits dissociate. The **Gβγ dimer** is the primary effector that directly binds to and activates GIRK channels.

4. **I_KACh Activation**: The binding of Gβγ to GIRK (Kir3.1/Kir3.4 heterotetramer in the heart) increases channel open probability, resulting in an outward potassium current that hyperpolarizes the membrane potential and shortens action potential duration (APD).

---

## Electrophysiological Effects

| Effect | Description |
|--------|-------------|
| **Hyperpolarization** | Increased K⁺ conductance shifts the resting membrane potential toward the K⁺ equilibrium potential (~−90 mV), making it more difficult to reach threshold. |
| **Reduced Heart Rate (Negative Chronotropy)** | In the SA node, I_KACh slows diastolic depolarization, delaying the onset of the next action potential. |
| **Slowed AV Conduction (Negative Dromotropy)** | ACh slows conduction through the AV node via combined effects on calcium and potassium currents. |
| **Shortened Atrial APD** | In atrial myocytes, I_KACh increases repolarizing current, abbreviating the action potential and reducing the effective refractory period. |

---

## I_KACh Channel Properties

- **Current Type**: Inwardly rectifying K⁺ current (Kir3.x family)
- **Subunit Composition**: Kir3.1 (GIRK1) / Kir3.4 (GIRK4) heterotetramer (atrial myocytes)
- **Conductance**: ~30–40 pS (single-channel)
- **Rectification**: Strong inward rectification due to Mg²⁺ and polyamine block at depolarized potentials
- **Activation Kinetics**: Rapid (τ ~ 30–100 ms at physiological [ACh])
- **Deactivation Kinetics**: Fast (τ ~ 100–300 ms after ACh removal)
- **Voltage Independence**: Channel activation via Gβγ is voltage-independent, but rectification makes the macroscopic current voltage-dependent

---

## Concentration-Dependent Modulation

ACh modulates I_KACh in a concentration-dependent manner:

- **Low [ACh] (< 0.1 μM)**: Minimal effect; primarily affects background K⁺ conductance near resting potential.
- **Moderate [ACh] (0.1–1 μM)**: Significant I_KACh activation; slows pacemaking, shortens atrial APD.
- **High [ACh] (> 1 μM)**: Maximal I_KACh activation; strong bradycardic effect, marked APD abbreviation.
- **Desensitization**: Prolonged ACh exposure leads to receptor desensitization, reducing I_KACh over time (time constant of seconds to minutes).

---

## Relevance to Computational Modeling

In the context of this ModelDB repository (accession #267298), ACh-mediated I_KACh is modeled to study:

- Parasympathetic regulation of cardiac pacemaking
- Atrial electrophysiology under vagal tone
- Drug effects on I_KACh (e.g., tertiapin-Q as a selective I_KACh blocker)
- Interactions between I_KACh and other ionic currents (I_CaL, I_f, I_NaK)

### Model Implementation Notes

The I_KACh formulation typically follows the structure:

```
I_KACh = g_KACh · (V_m - E_K) · f_activation
```

Where:
- `g_KACh` = maximal conductance of the ACh-activated K⁺ channel
- `V_m` = membrane potential
- `E_K` = potassium reversal potential
- `f_activation` = fraction of activated channels (governed by [ACh] and G-protein kinetics)

---

## Key References

1. **Breitwieser, G.E. & Szabo, G.** (1985). Uncoupling of cardiac muscarinic and β-adrenergic receptors from ion channels by a guanine nucleotide analogue. *Nature*, 317, 538–540. DOI: 10.1038/317538a0

2. **Kurachi, Y., Nakajima, T. & Sugimoto, T.** (1986). On the mechanism of activation of muscarinic K⁺ channels by adenosine in isolated atrial cells: role of GTP-binding proteins. *Pflügers Archiv*, 407, 264–274. DOI: 10.1007/BF00585108

3. **Wickman, K., Nemec, J., Gendler, S.J. & Clapham, D.E.** (1998). Abnormal heart rate regulation in GIRK4 knockout mice. *Neuron*, 20, 103–114. DOI: 10.1016/S0896-6273(00)80437-4

4. **Drici, M.D., Diochot, S., Terrenoire, C., Romey, G. & Lazdunski, M.** (2000). The bee venom peptide tertiapin underlines the contribution of I_KACh and I_KATP to acetylcholine-induced atrioventricular block. *Naunyn-Schmiedeberg's Archives of Pharmacology*, 361, 511–518. DOI: 10.1007/s002100000243

5. **Noma, A. & Trautwein, W.** (1978). Relaxation of the ACh-induced potassium current in the rabbit sinoatrial node cell. *Pflügers Archiv*, 377, 193–200. DOI: 10.1007/BF00582806

6. **Ito, H., Ono, K. & Noma, A.** (1999). Background conductance attributable to spontaneous opening of muscarinic K⁺ channels in rabbit sino-atrial node cells. *Journal of Physiology*, 514, 73–86. DOI: 10.1111/j.1469-7793.1999.073af.x

7. **Hibino, H., Inanobe, A., Furutani, K., Murakami, S., Findlay, I. & Kurachi, Y.** (2010). Inwardly rectifying potassium channels: their structure, function, and physiological roles. *Physiological Reviews*, 90, 291–366. DOI: 10.1152/physrev.00021.2009

8. **Lyashkov, A.E., Vinogradova, T.M., Zahanich, I., Li, Y., Younes, A., Nuss, H.B., Spurgeon, H.A., Maltsev, V.A. & Lakatta, E.G.** (2009). Cholinergic receptor signaling modulates spontaneous firing of sinoatrial nodal cells without integrated effects on pacemaker clock. *Circulation Research*, 105, 1171–1179. DOI: 10.1161/CIRCRESAHA.109.208857

---

## Summary

Acetylcholine, released from vagal nerve terminals, activates M2 muscarinic receptors on cardiac myocytes. The dissociated Gβγ subunits directly open GIRK (Kir3.1/Kir3.4) channels, producing the I_KACh current. This outward K⁺ current hyperpolarizes atrial and pacemaker cells, slows spontaneous depolarization in the SA node, and abbreviates atrial action potentials — collectively mediating the parasympathetic regulation of heart rate and atrial electrophysiology. Understanding this mechanism is fundamental to both experimental cardiac electrophysiology and its computational modeling.
