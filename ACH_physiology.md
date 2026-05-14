# Acetylcholine Modulation of Potassium Channels

## Overview

Acetylcholine (ACh) plays a critical role in regulating cardiac electrophysiology, primarily through its action on muscarinic M₂ receptors in the heart. One of the most important downstream effects of ACh signaling is the modulation of potassium (K⁺) channels, which contributes to the parasympathetic slowing of heart rate and alterations in action potential duration.

## Signaling Pathway

1. **ACh binds to muscarinic M₂ receptors** on the sarcolemma of cardiac myocytes (particularly in the sinoatrial (SA) node, atrioventricular (AV) node, and atrial tissue).
2. **M₂ receptor activation** leads to dissociation of the inhibitory G-protein (Gᵢ), releasing the Gᵢα and Gᵢβγ subunits.
3. **Gᵢβγ subunits directly activate the G-protein-gated inwardly rectifying potassium channel (GIRK/Kir3.x/I_KACh)**, increasing outward K⁺ current.
4. **Gᵢα subunits inhibit adenylyl cyclase (AC)**, reducing cAMP levels, which in turn decreases protein kinase A (PKA) activity and leads to indirect suppression of multiple K⁺ currents regulated by phosphorylation.

## Key Potassium Channels Modulated by ACh

### 1. I_KACh (GIRK / Kir3.1/Kir3.4)

- **Type:** Inwardly rectifying K⁺ channel
- **Mechanism:** Direct activation by Gᵢβγ subunits
- **Effect:** Increased K⁺ conductance; hyperpolarizes the membrane potential, shortens action potential duration (APD) in atrial cells, and decreases automaticity in the SA node
- **Significance:** This is the primary K⁺ channel modulated by ACh in the heart. The I_KACh current is the dominant mechanism by which vagal stimulation slows heart rate

### 2. I_K1 (Inward Rectifier / Kir2.1)

- **Type:** Inwardly rectifying K⁺ channel
- **Mechanism:** Indirectly modulated via reduced PKA-dependent phosphorylation following M₂ receptor activation
- **Effect:** Changes in background K⁺ conductance can modestly affect resting membrane potential and input resistance

### 3. I_Ks (Slow Delayed Rectifier / Kv7.1 + KCNE1)

- **Type:** Voltage-gated delayed rectifier K⁺ channel
- **Mechanism:** Indirectly suppressed via decreased PKA phosphorylation (reduced cAMP → reduced PKA activity)
- **Effect:** Reduction of I_Ks contributes to APD prolongation in ventricular tissue under some conditions; however, in atrial tissue, the dominant effect of I_KACh activation leads to net APD shortening

### 4. I_Kr (Rapid Delayed Rectifier / hERG / Kv11.1)

- **Type:** Voltage-gated delayed rectifier K⁺ channel
- **Mechanism:** Indirect modulation via cAMP/PKA pathway
- **Effect:** Decreased cAMP can reduce I_Kr amplitude, though the effect is generally smaller than for I_Ks

## Physiological Consequences

| Effect | Mechanism | Tissue |
|--------|-----------|--------|
| Decreased heart rate (negative chronotropy) | I_KACh activation → hyperpolarization & decreased automaticity | SA node |
| Slowed AV conduction (negative dromotropy) | I_KACh activation → reduced excitability | AV node |
| Shortened atrial APD | I_KACh activation → increased repolarizing K⁺ current | Atria |
| Decreased contractility (negative inotropy) | Reduced Ca²⁺ current (indirect via cAMP) + I_KACh | Atria |

## Computational Modeling Considerations

In the context of ModelDB entry 267298, the ACh-modulated potassium current (I_KACh) is a key component for simulating vagal effects on cardiac electrophysiology. Key modeling aspects include:

- **Time-dependent activation:** I_KACh activates with characteristic kinetics upon M₂ receptor stimulation
- **Concentration dependence:** The ACh dose-response relationship for I_KACh activation is typically modeled with a Hill coefficient and EC₅₀
- **Voltage dependence:** GIRK channels show inward rectification, which must be captured in the current formulation
- **Interaction with other currents:** ACh-mediated suppression of I_CaL and I_f must be considered alongside I_KACh activation

## Key References

1. **Breitwieser, G.E. & Szabo, G.** (1985). Uncoupling of cardiac muscarinic and β-adrenergic receptors from ion channels by a guanine nucleotide analogue. *Nature*, 317, 538–540. doi:10.1038/317538a0

2. **Kurachi, Y., Nakajima, T. & Sugimoto, T.** (1986). On the mechanism of activation of muscarinic K⁺ channels by adenosine in isolated atrial cells: role of GTP-binding proteins. *Pflügers Archiv*, 407, 264–274. doi:10.1007/BF00585306

3. **Logothetis, D.E., Kurachi, Y., Galper, J., Neer, E.J. & Clapham, D.E.** (1987). The βγ subunits of GTP-binding proteins activate the muscarinic K⁺ channel in heart. *Nature*, 325, 321–326. doi:10.1038/325321a0

4. **Wickman, K., Nemec, J., Gendler, S.J. & Clapham, D.E.** (1998). Abnormal heart rate regulation in GIRK4 knockout mice. *Neuron*, 20, 103–114. doi:10.1016/S0896-6273(00)80437-4

5. **Noma, A., Trautwein, W.** (1978). Relaxation of the ACh-induced potassium current in the rabbit sinoatrial node cell. *Pflügers Archiv*, 377, 193–200. doi:10.1007/BF00582810

6. **DiFrancesco, D.** (1993). Pacemaker mechanisms in cardiac tissue. *Annual Review of Physiology*, 55, 455–472. doi:10.1146/annurev.ph.55.030193.002323

7. **Hansen, J.P., Chen, R.S., Bhatt, D.K. & Bhatt, D.L.** (2006). Acetylcholine and cardiac potassium channels. *Pharmacological Reviews*, 58, 414–429.

8. **Lyashkov, A.E., Juhaszova, M. & Lakatta, E.G.** (2008). The integration of vagal and sympathetic modulation of heart rate in the sinoatrial node. *Journal of Cardiovascular Pharmacology*, 52, 127–134.
