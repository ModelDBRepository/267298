# Acetylcholine Modulation of Potassium Channels in Cardiac Myocytes

## Overview

Acetylcholine (ACh) is the primary neurotransmitter of the parasympathetic (vagal) nervous system and plays a critical role in regulating cardiac electrophysiology. One of its most important effects is the modulation of potassium (K⁺) channels, which contributes to the slowing of heart rate (negative chronotropy), decreased conduction velocity through the atrioventricular node (negative dromotropy), and reduced contractility (negative inotropy) in atrial tissue.

## Signaling Pathway

The modulation of potassium channels by ACh follows a well-characterized signaling cascade:

1. **ACh Release and Binding**: Vagal nerve stimulation releases ACh, which binds to **M₂ muscarinic receptors** on the cardiac myocyte membrane.

2. **G-Protein Activation**: The M₂ receptor is coupled to an inhibitory G-protein (Gᵢ). Upon ACh binding, the Gβγ subunit dissociates from the Gαᵢ subunit.

3. **Direct Activation of K_ACh Channels**: The liberated Gβγ subunit directly binds to and activates the **G-protein-gated inwardly rectifying potassium channel (K_ACh / GIRK)**. This is a membrane-delimited pathway that does not require second messengers such as cAMP.

4. **Indirect Inhibition via cAMP Reduction**: The Gαᵢ subunit inhibits adenylyl cyclase, reducing intracellular cAMP levels. This leads to:
   - Decreased protein kinase A (PKA) activity
   - Reduced phosphorylation of the L-type calcium channel and other PKA targets
   - Indirect suppression of the delayed rectifier potassium current (I_Kr and I_Ks) that depends on cAMP/PKA signaling

## Key Potassium Channels Modulated by ACh

### 1. K_ACh (GIRK1/GIRK4) — I_KACh

- **Gene**: *KCNJ3* (GIRK1) and *KCNJ5* (GIRK4)
- **Current**: I_KACh
- **Mechanism**: Direct activation by Gβγ subunits
- **Effect**: Increased outward K⁺ current, hyperpolarizing the membrane and shortening action potential duration (APD) in atrial myocytes
- **Regional Distribution**: Prominent in atrial and sinoatrial (SA) node cells; largely absent in ventricular myocytes

### 2. Delayed Rectifier K⁺ Channels — I_Kr and I_Ks

- **Genes**: *KCNH2* (hERG, I_Kr) and *KCNQ1/KCNE1* (I_Ks)
- **Current**: I_Kr (rapid delayed rectifier) and I_Ks (slow delayed rectifier)
- **Mechanism**: Indirect modulation through reduction of cAMP/PKA signaling; I_Ks is particularly sensitive as it is enhanced by PKA phosphorylation
- **Effect**: Reduced I_Ks contributes to APD prolongation when parasympathetic tone decreases sympathetic stimulation of this current

### 3. ACh-Activated K⁺ Current in SA Node

- **Current**: I_KACh (same molecular basis as atrial I_KACh)
- **Effect**: Increased I_KACh in SA node cells hyperpolarizes the maximum diastolic potential and decreases the slope of pacemaker depolarization, resulting in bradycardia

### 4. Acetylcholine-Sensitive Background K⁺ Current

- In some species, ACh also modulates a background (leak) K⁺ current that contributes to resting membrane potential regulation

## Electrophysiological Consequences

| Effect | Mechanism | Result |
|--------|-----------|--------|
| Hyperpolarization | Increased I_KACh | More negative diastolic potential in SA node |
| Reduced automaticity | Hyperpolarization + decreased I_f (via cAMP reduction) | Slower heart rate |
| Shortened atrial APD | Increased I_KACh | Shorter atrial action potential |
| Decreased AV node conduction | Reduced I_CaL (via cAMP) + hyperpolarization | Slower AV conduction |
| Reduced I_Ks (indirect) | Decreased PKA phosphorylation | Context-dependent APD effects |

## Computational Modeling Considerations

When implementing ACh modulation of K⁺ channels in cardiac electrophysiology models:

1. **I_KACh Formulation**: The current is typically modeled as a time-independent (instantaneous) inward-rectifying current with voltage-dependent gating and ACh concentration dependence:
   - I_KACh = g_KACh · [ACh]/(K_d + [ACh]) · (V - E_K) · rectification_factor(V)

2. **Dose-Response**: The ACh concentration–response relationship for I_KACh activation follows a Hill equation with a K_d of approximately 10–100 nM and a Hill coefficient of ~1–2.

3. **Reversibility**: Upon ACh removal, I_KACh deactivates with a time constant on the order of seconds, reflecting G-protein hydrolysis kinetics.

4. **Sympathetic–Parasympathetic Interaction**: ACh inhibits β-adrenergic stimulation by reducing cAMP. This "accentuated antagonism" should be accounted for in models that include both sympathetic and parasympathetic inputs.

## Key References

1. **Breitwieser GE, Szabo G.** (1985). Uncoupling of cardiac muscarinic and β-adrenergic receptors from ion channels by a guanine nucleotide analogue. *Nature*, 317(6037):538–540. doi:10.1038/317538a0

2. **Kurachi Y, Nakajima T, Sugimoto T.** (1986). On the mechanism of activation of muscarinic K⁺ channels by adenosine in isolated atrial cells: involvement of GTP-binding proteins. *Pflügers Archiv*, 407(3):264–274. doi:10.1007/BF00585306

3. **Logothetis DE, Kurachi Y, Galper J, Neer EJ, Clapham DE.** (1987). The βγ subunits of GTP-binding proteins activate the muscarinic K⁺ channel in heart. *Nature*, 325(6102):321–326. doi:10.1038/325321a0

4. **Wickman K, Clapham DE.** (1995). Ion channel regulation by G proteins. *Physiological Reviews*, 75(4):865–885. doi:10.1152/physrev.1995.75.4.865

5. **Noma A, Trautwein W.** (1978). Relaxation of the ACh-induced potassium current in the rabbit sinoatrial node cell. *Pflügers Archiv*, 377(3):193–200. doi:10.1007/BF00584272

6. **DiFrancesco D, Ducouret P, Robinson RB.** (1989). Muscarinic modulation of cardiac rate at low acetylcholine concentrations. *Science*, 243(4891):669–671. doi:10.1126/science.2916119

7. **Hibino H, Inanobe A, Furutani K, Murakami S, Findlay I, Kurachi Y.** (2010). Inwardly rectifying potassium channels: their diverse molecular functions and roles in cardiac electrophysiology. *Physiological Reviews*, 90(1):291–366. doi:10.1152/physrev.00021.2009

8. **Katz AM.** (2006). *Physiology of the Heart*. 5th edition. Lippincott Williams & Wilkins. — Chapter on autonomic regulation of cardiac electrophysiology.

9. **Kneller J, Zou R, Vigmond EJ, Wang Z, Nattel S.** (2002). Cholinergic atrial fibrillation in a computer model of a two-dimensional sheet of canine atrial cells with realistic ionic properties. *Circulation Research*, 90(9):E73–E87. doi:10.1161/01.RES.0000019783.88094.BA

10. **Zhang H, Holden AV, Noble D, Boyett MR.** (2002). Analysis of the chronotropic effect of acetylcholine on sinoatrial node cells. *Journal of Molecular and Cellular Cardiology*, 34(10):1341–1356. doi:10.1006/jmcc.2002.2059

---

*This document is part of the educational materials for ModelDB entry 267298, which models cardiac electrophysiology with acetylcholine effects.*
