# Patient-Driven Selection Sweep Test for Covert Awareness with Liveness and Canary Controls

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Consciousness Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=consciousness-technologies)

---

### Why We Invented This Technology
People left unresponsive after brain injury are tested for hidden awareness with a spoken-command EEG task, and the test misses many of them. Li et al. (BMC Neurology, September 2026) found only 6 of 56 unresponsive patients (10.7%) tested positive and noted that even healthy controls often grew sleepy during the task, while a brain-computer interface protocol in Communications Medicine (2026) found decodable activity in 8 of 11 patients diagnosed as unresponsive. That gap, alongside a 2026 European Journal of Neurology pooled analysis of 1,248 patients (seen only via a secondary summary), suggests the test, not the patient, is often what fails. Published estimates put hidden awareness at about 14-25% of patients diagnosed as unresponsive, and withdrawal of life support is the leading cause of death in this group, so a false negative can mean a conscious person is treated as absent or allowed to die. The total affected is likely in the hundreds of thousands worldwide, though that figure is my estimate and not from the searches, and most hospitals lack the fMRI or expert EEG teams to test at all.

### The Innovation
## Abstract
This bedside method inverts command-following testing. The patient is not asked to produce a cued, sustained response; instead the patient acts as the selection operator of a small genetic algorithm. Two familiar audio streams compete; a randomly chosen one is named as the target, and any weak, late or intermittent physiological response makes its clips reproduce. Awareness evidence is the direction of the resulting allele-frequency sweep relative to the randomised instruction, accumulated across days by an anytime-valid betting test. Three controls borrowed from malware defence (a known-answer liveness probe, canary epochs and arousal-triggered "on-access" testing) separate "no instruction-following" from "untestable now". Hardware is surface EMG, nasal pressure and headphones.

## Background & Prior Work
Covert awareness (cognitive motor dissociation, CMD) is detected by fMRI or EEG motor-imagery command following (Owen 2006; Claassen 2019; Bodien 2024). These tests need sustained imagery in fixed, time-locked blocks during a scheduled session. Cheaper channels exist:
- **Pupillometry:** dilation during mental arithmetic, scored as at least 3 of 5 dilations in a set ([Neurocritical Care 2024](https://link.springer.com/article/10.1007/s12028-024-01983-7)).
- **EMG:** subthreshold responses to command (Bekinschtein 2008).
- **Sniffing:** nasal sniff responses (Arzi 2020).
- **Repetition:** repeated behavioural examinations reduce misdiagnosis (Wannez 2017).

All of these keep fixed tasks, fixed windows and examiner-chosen timing, and all read a failed session as a negative. Genetic algorithms appear in this field only offline, for feature selection ([PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0219683)) or model fitting. The present concept differs in three ways: the patient's responses drive selection, the evidence is the instruction-contingent sweep direction, and every negative is gated by a liveness control.

## Competitive Landscape & Strategic Edge
The field is led by academic EEG/fMRI centres, handheld pupillometer vendors and clinical EEG suppliers. Their shared blind spots are:
1. They treat the test as a signature scan (one predefined response in one time-locked window), which fails when response latency jitters or arousal fluctuates.
2. They test on the examiner's schedule.
3. They lack a positive control, so "channel closed" and "no response" are conflated.

Malware defence solved analogous problems with known-answer test files, honeytokens, on-access scanning and evolutionary fuzzing for dormant triggers. This design ports those patterns. Its statistical validity rests on randomisation, not on a trained classifier, so no normative database or specialist interpretation is needed, and it uses commodity sensors.

## Core Concept
**Principle.** Two equally familiar audio streams, A and B, are cut into 2–4 s clips. Examples are voice messages from two relatives, or two favourite songs. Stream identity is the tag locus of a probe genome. At the start of each epoch the system randomly draws a target T ∈ {A, B} with probability 0.5. It then plays an instruction such as: "Let's bring back Mum's voice. Whenever you hear her, try to clench your jaw. Any small try counts." The clips the patient responds to gain fitness and reproduce, so the mix audibly shifts toward the chosen stream. This gives the patient feedback and a sense of agency. No sustained imagery and no precise timing are required, and unresponsive spells only add neutral drift.

**Hardware (all existing).**
- A tablet or mini-PC.
- A 4–8 channel biosignal amplifier of the ADS1299 class, sampling at 1 kHz.
- Ag/AgCl surface electrodes on the masseter, both forearm flexors and the frontalis.
- A nasal cannula on a ±500 Pa differential pressure sensor sampled at 100 Hz. It is disabled when the upper airway is bypassed by a cuffed tracheostomy.
- One ECG lead.
- Closed headphones at 60–70 dB SPL, so staff cannot hear the instructions.

Signal features are computed as follows:
- **EMG:** band-pass 20–450 Hz with a mains notch, then RMS in 250 ms bins.
- **Probe response r:** the largest baseline-normalised deviation in the response window, scaled by median and MAD of the 2 s before the clip, taken across the instructed effector's channels.
- **Sniff:** peak inspiratory pressure relative to the median of the previous five breaths.

**Inner loop (minutes).** An epoch is two generations of 12 probes, with 6–16 s between probes, lasting about 4 minutes.
1. Generation 1 is balanced: 6 A clips and 6 B clips in random order.
2. Rank-based selection on r sets the tag frequency of generation 2, clamped to 0.25–0.75.
3. The epoch statistic is the sign of the Price-equation selection differential at the tag locus, S_k = sign(Cov(w, g)), where w is rank fitness and g = +1 for target-tagged probes and −1 otherwise.

Swapping T flips S_k exactly. Under the null hypothesis that responses do not depend on the instruction, S_k is therefore a fair coin. This holds whatever the patient's automatic preferences, spontaneous movements or the system's adaptive choices, because T is randomised by the device.

**Evidence accumulation.** A test martingale E_n = Π(1 + λ_k·S_k) is updated after each valid epoch. The stake λ_k is set from past epochs only: λ_k = clip(2p̂ − 1, 0.1, 0.6), starting at 0.3. "Instruction-contingent selection" is declared when E_n ≥ 100, which gives a false-positive probability ≤ 0.01 by Ville's inequality at any stopping time. Testing can therefore run opportunistically for days without a multiplicity penalty.

Calculated estimates of the time required:
- A patient who steers 80% of epochs crosses the threshold in about 24 epochs.
- A patient who steers 65% of epochs needs about 100 epochs.

A mirrored martingale tests the hypothesis "win rate ≥ 0.65". Each win multiplies it by 0.65 and each loss by 1.65. When it reaches 20, the device reports "a ≥65% responder is excluded during channel-open epochs". This takes about 86 epochs if performance is at chance.

**Malware-derived controls.**
- **Liveness probe (EICAR analogue).** Three of the 24 probes carry a 50 ms broadband burst at no more than 80 dB SPL. A burst should evoke a brainstem-level response in any open channel: blink or post-auricular EMG, cardiac deceleration or a respiratory pause. An exact rank-sum test of 3 against 21 probes has a minimum p of 1/2024, so each epoch can pass or fail on its own. Epochs that fail are labelled "channel closed" and excluded. Sedation, sleep, a displaced headphone and a detached electrode all produce this label and never a negative. Burst spectrum and duration mutate each epoch (polymorphism) to limit habituation.
- **Canary epochs (honeytoken).** One epoch in five draws a target but plays a duration-matched neutral sentence. Its martingale must stay near 1. A canary value above 20 flags leakage or a software fault and suspends verdicts.
- **On-access scanning.** A continuous arousal index is formed as the first principal component of tonic EMG, heart rate, RMSSD, respiratory variability and optional eyelid video over the trailing 24–48 h. An epoch launches only when the index exceeds the genome's gate quantile for at least 60 s, at least 20 min have passed since the last epoch, and no care pause is active. The cap is 20 epochs per day.
- **Polarity tier.** After a positive, the instructions randomise polarity ("respond to every voice except Mum's"). This separates volition from automatic priming by the named stream.

**Outer loop (days).** A steady-state genetic algorithm of 8–12 protocol genomes searches for each patient's trigger conditions, in the way a coverage-guided fuzzer searches for the conditions that wake dormant code. The loci are:

| Locus | Alleles |
|---|---|
| Effector | jaw, left hand, right hand, brow, sniff, "any way you can" |
| Instruction voice | clinician, relative 1, relative 2 |
| Reminder spacing | every 3, 6 or 12 probes |
| Response window | 0.5–4 s, 1–8 s, 2–12 s |
| Inter-probe interval | 6–10 s, 10–16 s |
| Arousal gate quantile | 50th, 70th, 85th |
| Clip length | 2 s, 4 s |

This gives 1,944 combinations. Fitness is the epoch's standardised selection differential. Operators are tournament selection of size 2, uniform crossover, a mutation rate of 0.1 per locus, and one random immigrant per eight epochs. Evolution affects only power, never validity.

The outputs are one of three verdicts (untestable, channel open without instruction-contingent selection, or instruction-contingent selection demonstrated) and a responsiveness chronogram for scheduling clinician examinations.

## Physics & Logical Feasibility
Nothing here exceeds established measurement capability. Surface EMG resolves microvolt-level subthreshold activation. Cannula pressure sensing of sniffs is standard respiratory instrumentation. Bursts at or below 80 dB SPL are within common occupational noise limits. The validity argument is purely design-based: the device randomises the target, so the null distribution of each epoch's sign is exactly symmetric however the stimuli were adapted. Ville's inequality then bounds the error at arbitrary stopping times.

Critical assumptions are:
- The patient retains hearing, enough language to parse a short instruction, and at least one modulable effector or breath channel.
- Stream clips are loudness-matched.
- Instruction audio does not reach staff.

Liveness verifies the peripheral and brainstem auditory path and the sensor chain. It does not verify cortical language function, so the middle verdict is deliberately not labelled "unaware".

## Implementation Readiness & Key Constraints
**Months 0–6.** Write open-source software for acquisition, the epoch engine, the martingales and the genetic algorithm. Bench-test with simulated responders at set win rates to confirm the error bounds and epoch counts.

**Months 6–12.** Test healthy volunteers who are instructed to respond minimally and only intermittently. Tune the liveness probe.

**Months 12–30.** Run an observational ICU and rehabilitation pilot alongside standard CRS-R, and EEG where available, under ethics approval.

Dependencies are an amplifier with existing electrical-safety certification, family-supplied audio, and nursing workflow for electrode care and the pause button. The main challenges are electrode stability over days, ICU electrical noise, sedation logging and consent by surrogates. The estimated development budget is under $100,000: five units at about $2,000 each, roughly half an engineer-year, and pilot consumables. These are estimates.

## Utility & Purpose
About one in four behaviourally unresponsive patients showed task-based brain activation in a multicentre cohort (Bodien 2024). Most hospitals cannot run those tests, and single sessions miss fluctuating patients. This method offers continuous, low-burden testing at the patient's best moments. The task tolerates weak, slow and sporadic effort, and the report distinguishes untestable periods from informative negatives. Beneficiaries are patients facing prognosis and withdrawal-of-care decisions, their families, neurocritical care and rehabilitation teams, and low-resource hospitals. Immediate uses are triage for specialist EEG or fMRI, timing of behavioural examinations, and identifying a usable effector for later communication aids.

## Potential Applications & Impact
- **Communication.** The evolved protocol genome (best effector, voice, latency window and arousal signature) is itself a personalised starting configuration for yes/no communication interfaces.
- **Research.** The chronogram gives a quantitative measure of responsiveness fluctuation for trials of amantadine, zolpidem or neuromodulation, where the test moment confounds outcomes.
- **Other populations.** The three-verdict structure with a liveness-gated negative could transfer to delirium screening, paediatric assessment, intraoperative awareness monitoring and advanced dementia care.

More broadly, the design shows a general pattern: use randomised-instruction selection sweeps as anytime-valid evidence wherever a human can only emit sparse, unreliable signals. Open publication keeps this pattern available to low-cost device makers and public health systems.

## Market/Adoption Feasibility (If Applicable)
Estimated bill of materials is $1,500–2,500 per bedside unit, with consumables limited to electrodes and cannulae. Setup resembles ECG lead placement and needs no neurophysiologist. The system is positioned first as a research-use adjunct to guideline-recommended behavioural assessment, and it does not replace clinician judgment. Later clinical marketing would need regulatory review as a diagnostic aid, and the pathway depends on jurisdiction. Barriers are evidence generation against EEG/fMRI reference tests, nursing time, and reimbursement. Enablers are commodity biosignal boards, guidelines that already endorse seeking covert awareness, and families' willingness to supply personalised audio.

## Risk & Counterarguments
- **False negatives.** Aphasia, deafness, severe spasticity or paralysis of all monitored effectors will cause misses. The middle verdict must never justify withdrawing care.
- **Automatic priming.** Priming by the named stream could yield a false positive, hence the polarity tier.
- **Slow search.** The genetic algorithm sees few epochs per day and may not converge. Validity is unaffected, but power suffers.
- **Liveness habituation.** Habituation to the bursts could mislabel open channels as closed.
- **Leakage.** Staff or family cueing would break randomisation. Headphones and canaries mitigate this but do not eliminate it.
- **Ethics.** Concerns include surrogate consent, the emotional load of family voices, disclosure of uncertain positives, and continuous monitoring data.

## Open Questions & Future Research Directions
- Which liveness response is most habituation-resistant across aetiologies?
- Does audible sweep feedback measurably raise engagement compared with a non-adaptive mix?
- How do sedatives shift the arousal index and gate?
- Can a magnitude-weighted martingale shorten time-to-decision without losing robustness?
- What epoch budget gives acceptable sensitivity against EEG/fMRI reference standards?

Extensions include adding low-density EEG or pupil channels as further effector alleles, sharing protocol genomes across patients as warm starts, a tactile-stream version for deaf patients, and a transition from the positive verdict to binary communication using the same sweep mechanic.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis whose central mechanism is new relative to what was found. The closest prior art is pupillometric command following ([PMC11335945](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11335945/)), EMG and sniff paradigms, and offline genetic-algorithm feature selection ([PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0219683)). None uses the patient as the selection operator, takes an allele-frequency sweep against a randomised instruction as the evidence, gates negatives with a known-answer probe, or applies anytime-valid inference. Three searches found no such combination. That is not proof of absence: the searches were limited, and each component (interactive evolutionary computation, e-processes, EMG command following) exists separately.

## References & Prior Art Checks
From recall:
- Owen et al., Science 2006
- Claassen et al., NEJM 2019
- Arzi et al., Nature 2020
- Bekinschtein et al., JNNP 2008
- Wannez et al., Ann Neurol 2017
- Price, Nature 1970
- Takagi, Proc IEEE 2001
- Ramdas et al., Statistical Science 2023
- EICAR test file
- AFL fuzzer

Found by search:
- [Bodien et al., NEJM 2024](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7617195/)
- [Neurocritical Care 2024 pupillometry](https://link.springer.com/article/10.1007/s12028-024-01983-7)
- [Pupillometry proof-of-concept](https://www.biorxiv.org/content/10.1101/525212.full.pdf)

**Prior art searched:**
1. Query: `genetic algorithm OR evolutionary closed-loop stimulus optimization "disorders of consciousness" command following personalized adaptive paradigm`. No direct match. Used: [GA-fitted DoC models](https://www.biorxiv.org/content/10.1101/2024.10.16.618720v2.full), [adaptive ERP-BCI stimulus selection](https://arxiv.org/pdf/1707.00375).
2. Query: `covert consciousness bedside low-cost EMG OR sniff OR pupillometry command following arousal-triggered automated repeated assessment cognitive motor dissociation`. Used: [PMC11335945](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11335945/). No arousal-triggered automated testing was returned.
3. Query: `"interactive evolutionary computation" physiological signals fitness patient selection OR "anytime-valid" sequential test "cognitive motor dissociation" OR "disorders of consciousness"`. Used: [PLOS ONE GA feature selection](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0219683), [IEC overview](https://en.wikipedia.org/wiki/Interactive_evolutionary_computation).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/patient-driven-selection-sweep-test-for-covert-awareness-with-liveness-and-canary-controls)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-patient-driven-selection-sweep-test-for-covert-awareness-with-liveness-and-canary-controls)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-patient-driven-selection-sweep-test-for-covert-awareness-with-liveness-and-canary-controls)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Patient-Driven-Selection-Sweep-Test-for-Covert-Awareness-with-Liveness-and-Canary-Controls.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Patient-Driven-Selection-Sweep-Test-for-Covert-Awareness-with-Liveness.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Patient-Driven-Selection-Sweep-Test-for-Covert-Awareness-with-Livene.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ZmCFQyx38edt-ayJbfOGPuLbLO8EWQKc4iQqH5-f3hA)
- [View Implementation Guide on Arweave](https://arweave.net/eZnVRd1bWswvoE8Ph57t47P_ZTzJyu_fMK7mz7D65Co)

**Suggested Citation:**
> Unpatentable.org (2026). *Patient-Driven Selection Sweep Test for Covert Awareness with Liveness and Canary Controls.* Defensive Publication Series.
> https://unpatentable.org/innovation/patient-driven-selection-sweep-test-for-covert-awareness-with-liveness-and-canary-controls

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Consciousness Technologies",
  "published": "2026-12-12",
  "arweave_main_tx": "ZmCFQyx38edt-ayJbfOGPuLbLO8EWQKc4iQqH5-f3hA",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "eZnVRd1bWswvoE8Ph57t47P_ZTzJyu_fMK7mz7D65Co",
  "value_unlocked": "$28B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
