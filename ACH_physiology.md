# Acetylcholine Modulation of Potassium Channels

## Overview

Acetylcholine (ACh) is a key neurotransmitter in the autonomic nervous system that exerts profound effects on cardiac electrophysiology, particularly through the modulation of potassium (K⁺) channels. In the heart, ACh is released from vagal nerve terminals and acts primarily on muscarinic M₂ receptors, which are coupled to inhibitory G-proteins (Gᵢ/Gₒ). This signaling cascade leads to the activation of specific K⁺ currents and the modulation of others, resulting in decreased heart rate (negative chronotropy), slowed conduction through the atrioventricular node (negative dromotropy), and reduced contractility (negative inotropy).

---

## Key Potassium Channels Modulated by ACh

### 1. G-Protein-Gated Inwardly Rectifying K⁺ Channel (I_KACh / GIRK)

The **acetylcholine-activated potassium current (I_KACh)**, also known as the **GIRK current**, is the most prominent and well-studied K⁺ channel modulated by ACh in the heart.

- **Molecular identity**: Tetrameric assembly of GIRK1 (Kir3.1/KCNJ3) and GIRK4 (Kir3.4/KCNJ5) subunits in atrial myocytes.
- **Mechanism**: Upon ACh binding to M₂ receptors, the βγ subunits of the activated Gᵢ protein directly bind to and activate GIRK channels, increasing their open probability.
- **Current properties**: Strong inward rectification; carries a hyperpolarizing outward current at resting potentials, contributing to the diastolic depolarization slope reduction in pacemaker cells.
- **Physiological effect**: Slows sinus node automaticity and shortens atrial action potential duration (APD).

> **Computational modeling note**: In this ModelDB repository (accession 267298), the `kir.mod` file implements an inwardly rectifying K⁺ current that corresponds to the I_KACh pathway. The `ach_exp.py` script contains the experimental protocol for ACh application.

### 2. ACh-Sensitive Delayed Rectifier K⁺ Current (I_Ks)

- **Modulation**: ACh, via M₂ receptor activation and the subsequent decrease in cAMP, reduces protein kinase A (PKA) phosphorylation of KvLQT1/minK channels, thereby **decreasing** I_Ks.
- **Physiological effect**: Contributes to APD prolongation in ventricular tissue under vagal tone, though the effect is more pronounced in atrial cells.

### 3. Transient Outward K⁺ Current (I_to)

- **Modulation**: I_to can be indirectly modulated by ACh through the cAMP/PKA pathway, though the effect is generally modest compared to I_KACh.
- **Molecular identity**: Kv4.3 (KCND3) and Kv1.4 (KCNA4) channels.
- **Physiological effect**: Subtle changes in the notch of the action potential and early repolarization.

### 4. ATP-Sensitive K⁺ Channel (I_KATP)

- **Modulation**: ACh can indirectly influence I_KATP through metabolic signaling cascades. Under ischemic conditions, vagal stimulation may modulate I_KATP opening.
- **Molecular identity**: Kir6.2/SUR2A in cardiac myocytes.
- **Physiological effect**: Action potential shortening during metabolic stress.

### 5. Calcium-Activated K⁺ Currents (I_KCa)

- **Modulation**: ACh-induced changes in intracellular Ca²⁺ handling (via reduced I_CaL) indirectly affect calcium-activated K⁺ currents.
- **Relevant subtypes**: SK channels (small-conductance, KCNN family), BK channels (large-conductance, KCNMA1).
- **Computational note**: The `cagk.mod` and `kcasimple.mod` files in this repository model Ca²⁺-activated K⁺ channels.

---

## Signal Transduction Pathway

```
ACh → M₂ Receptor → Gᵢ/Gₒ Protein
                          │
                          ├──→ βγ subunits → Direct activation of GIRK (I_KACh)
                          │
                          └──→ αᵢ subunit → Inhibition of Adenylyl Cyclase
                                              → ↓ cAMP → ↓ PKA
                                              → ↓ Phosphorylation of:
                                                   • L-type Ca²⁺ channels (↓ I_CaL)
                                                   • Delayed rectifier K⁺ channels (↓ I_Ks)
                                                   • Ryanodine receptors
                                                   • Phospholamban
```

---

## Concentration-Dependent Effects

| [ACh] (μM) | Primary Effect | Dominant K⁺ Current | Cardiac Region |
|---|---|---|---|
| 0.001–0.01 | Subthreshold, minimal effect | — | — |
| 0.01–0.1 | Onset of I_KACh activation | I_KACh (GIRK) | SA node, Atria |
| 0.1–1.0 | Strong I_KACh activation, ↓ I_CaL | I_KACh, I_Ks (↓) | SA node, Atria, AV node |
| 1.0–10.0 | Maximal I_KACh, significant ↓ cAMP | I_KACh, I_Ks, I_to | All cardiac regions |
| >10.0 | Possible non-specific effects | Multiple | Variable |

---

## Key References

1. **Breitwieser, G.E. & Szabo, G.** (1985). Uncoupling of cardiac muscarinic and β-adrenergic receptors from ion channels by a guanine nucleotide analogue. *Nature*, 317, 538–540. DOI: 10.1038/317538a0

2. **Kubo, Y., Reuveny, E., Slesinger, P.A., Jan, Y.N. & Jan, L.Y.** (1993). Primary structure and functional expression of a rat G-protein-coupled muscarinic potassium channel. *Nature*, 364, 802–806. DOI: 10.1038/364802a0

3. **Krapivinsky, G., Gordon, E.A., Wickman, K., Velimirović, B., Krapivinsky, L. & Clapham, D.E.** (1995). The G-protein-gated atrial K⁺ channel I_KACh is a heteromultimer of two inwardly rectifying K⁺-channel proteins. *Nature*, 374, 135–141. DOI: 10.1038/374135a0

4. **Wickman, K., Nemec, J., Gendler, S.J. & Clapham, D.E.** (1998). Abnormal heart rate regulation in GIRK4 knockout mice. *Neuron*, 20, 103–114. DOI: 10.1016/S0896-6273(00)80437-1

5. **DiFrancesco, D.** (1993). Pacemaker mechanisms in cardiac tissue. *Annual Review of Physiology*, 55, 455–472. DOI: 10.1146/annurev.ph.55.030193.002323

6. **Harvey, R.D. & Belevych, A.E.** (2003). Muscarinic regulation of cardiac ion channels. *British Journal of Pharmacology*, 139, 1074–1084. DOI: 10.1038/sj.bjp.0705338

7. **Noma, A., Trautwein, W.** (1978). Relaxation of the ACh-induced potassium current in the rabbit sinoatrial node cell. *Pflügers Archiv*, 377, 193–200. DOI: 10.1007/BF00582816

8. **Ito, H., Ono, K. & Noma, A.** (1995). Background conductance attributable to spontaneous opening of muscarinic K⁺ channels in rabbit sino-atrial node cells. *The Journal of Physiology*, 486, 247–261. DOI: 10.1113/jphysiol.1995.sp020804

9. **Hille, B.** (2001). *Ion Channels of Excitable Membranes*, 3rd Edition. Sinauer Associates, Sunderland, MA. ISBN: 978-0878933211

10. **Noble, D., Noble, S.J., Bett, G.C., Earm, Y.E., Ho, W.K. & So, I.S.** (1991). The role of sodium-calcium exchange during the cardiac action potential. *Annals of the New York Academy of Sciences*, 639, 334–353. DOI: 10.1111/j.1749-6632.1991.tb17323.x

---

## Relationship to This Computational Model (ModelDB #267298)

This repository contains a computational model of cardiac electrophysiology that includes several K⁺ channel implementations relevant to ACh signaling:

| Model File | Current | Relevance to ACh Signaling |
|---|---|---|
| `kir.mod` | Inwardly rectifying K⁺ (I_KACh) | Direct target of ACh via Gβγ pathway |
| `cagk.mod` | Ca²⁺-activated K⁺ (I_KCa) | Indirectly modulated via Ca²⁺ changes |
| `kcasimple.mod` | Simplified Ca²⁺-activated K⁺ | Indirectly modulated via Ca²⁺ changes |
| `km.mod` | Muscarinic K⁺ current | Directly activated by ACh |
| `kd.mod` | Delayed rectifier K⁺ | Modulated via cAMP/PKA pathway |
| `kdrca1.mod` | Ca-dependent delayed rectifier | Modulated via Ca²⁺ and cAMP |
| `kaprox.mod` | A-type K⁺ current (proximal) | Indirectly affected |
| `KahpM95.mod` | Afterhyperpolarization K⁺ (Kahn 1995) | Indirectly affected via Ca²⁺ |

The `ach_exp.py` script provides the simulation protocol for studying ACh effects on these channel populations.

---

*This document was contributed as part of an educational project on cardiac signaling pathways and their computational modeling.*
