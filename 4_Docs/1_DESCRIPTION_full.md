# Smart Pain Indicator: full project description

## The problem

Many individuals with intellectual or developmental disabilities and other communication difficulties cannot reliably communicate when they are experiencing pain. Consequently, pain may go unnoticed, while assessment often depends on intermittent observation and caregivers' subjective interpretation. Validated observational scales exist, such as DisDAT, NCCPC-R, NCAPC, PAIC-15 and PADS [1-5], but they are completed by a person at specific moments, so changes between checks, at night or across shift handovers can be missed. This can delay attention and make changes from an individual's usual condition difficult to recognize.

## The proposed solution

This project proposes an intelligent wearable system that monitors physiological and behavioral indicators associated with possible pain-related changes: heart rate, heart rate variability, skin temperature, and movement patterns. Pain is known to raise autonomic arousal, typically increasing sympathetic and decreasing parasympathetic (vagal) activity, which shows as a higher heart rate and lower heart rate variability [6, 7]. The system establishes an individualized baseline and identifies meaningful deviations over time. It combines multiple signals with contextual information, such as activity and sleep, and observations recorded by caregivers.

**Where it is worn.** The primary form is a soft wristband with one sealed sensor module, because it is familiar, quick for staff to put on and remove, and matches the software prototype. An upper-chest (sub-clavicular) patch is the planned alternative for people who repeatedly remove wrist devices or whose wrist signal quality is poor; the chest also gives cleaner heart-rate-variability readings during movement. Both forms use the same electronics and the same software.

## How it works

The wristband contains a photoplethysmography (PPG) sensor, a skin-temperature sensor and an accelerometer. Every minute it records heart rate, a heart-rate-variability estimate (RMSSD), skin temperature and activity level. A quality check discards windows corrupted by movement. During an initial learning period of about two days, verified by caregivers as a normal period, the device builds a personal baseline for each context (rest or activity, day or night), so each person is compared only with their own usual pattern. After that, every new window is scored by how far it deviates from that baseline, in directions associated with physiological arousal (for example, higher heart rate with lower variability).

To limit false alerts, a change must persist across consecutive windows before an alert is raised, repeated alerts are suppressed for a cooldown period, and learning is paused during unusual periods so the baseline is not distorted. Alerts have three levels:

- **L1:** a note on the dashboard only, with no notification
- **L2:** a prompt to review soon, sent to the caregiver's phone
- **L3:** an urgent check, sent to the caregiver's phone

Alerts are sent by Bluetooth Low Energy to the caregiver's phone or pager; nothing alerts the wearer. The caregiver then assesses the person with a validated observational scale suited to the person (for example, NCCPC-R for children, NCAPC or PADS for adults, or DisDAT for an individual distress profile) [1-3, 5] and taps "pain" or "not pain". This feedback is used to tune thresholds and, in later versions, to retrain the model. Analysis runs on the device, so alerts work without internet; a cloud service adds history, trends, retraining and updates.

## How the personal baseline and the AI work

The intelligence is a lightweight, personalised machine-learning model that runs directly on the wristband (edge AI), so no raw data has to leave the device. For each person and each context, the model continuously learns the statistical distribution of that person's own signals (heart rate, the logarithm of heart-rate variability, and skin temperature). It then measures how unusual each new minute is relative to that person's own distribution, using a multivariate distance (Mahalanobis distance), and only counts changes in physiologically meaningful directions. The model needs about 100 bytes of memory per context and no labelled data, and the code is written without external libraries so it can be ported to a low-power microcontroller (candidates: nRF52840 or ESP32-S3).

Because the model learns from each individual rather than from a population average, it adapts to people whose resting heart rate, variability or temperature differ from textbook values. Planned next steps: train deeper models (for example, sequence models, as explored in [8, 9]) in the cloud on consented, labelled data collected with caregiver assessments, and compare them against this lightweight baseline model before deploying anything to the device.

## Software prototype results (simulated data)

A working software prototype (folder 3_Prototype) simulates seven days of one-minute wearable data for each of 30 virtual people who differ in resting heart rate, variability and temperature. It injects pain-like events, plus anxiety episodes and fever that have a similar signature on purpose. Parameters were tuned on 10 people, and all results below come from the 20 held-out people (5 evaluation days each, 88 pain-like events):

| Method | Pain-like events caught | Quiet-time false alarms per day |
|---|---|---|
| Personal baseline, L2 or higher | 80% (median delay 10 minutes) | 0.52 |
| One threshold for all, tuned on the training people | 16% | 0.53 |
| One threshold for all, textbook (HR > 100 or HRV < 20) | 47% | 5.2 |

At the same false-alarm rate, the personal baseline caught five times more events than a shared threshold. These are simulated data written by the team, so they show that the pipeline logic works, not clinical accuracy.

## Pain versus anxiety, fever and other causes

The monitored signals are not specific to pain. In the simulation, 67% of anxiety episodes also raised an L2 alert, and every fever was flagged. The system handles this in three ways:

1. **It reports change, not pain.** Alerts say "change from this person's normal", and any sustained rise in arousal in a person who cannot speak is worth checking, whatever the cause.
2. **The caregiver supplies the context.** The confirming scale and the caregiver's notes (recent medication, fever, a change in routine) separate pain from other causes. Fever also has a distinct pattern: a slow rise in skin temperature over hours rather than a sharp heart-rate change.
3. **Feedback improves specificity over time.** The caregiver's pain or not-pain answers are logged, so later models can learn each person's own difference between pain and other arousal.

A second sensing phase adds electrodermal activity (EDA) electrodes, which may add further information. Whether this improves separation from anxiety must be tested, not assumed.

## Stage, limitations and next steps

The project is currently at the concept and prototype stage. The software prototype runs on simulated data (not patient data); it is not clinical evidence, and nothing has been built in hardware yet. Real-world accuracy will be evaluated in supervised studies.

Next steps follow four stages:

1. Hardware concept: sensor placement and housing design.
2. Bench testing of signal quality and motion artifacts.
3. A study with healthy adult volunteers, with ethics approval, to test wear comfort and signal quality.
4. Supervised clinical validation with ethical approval, consent and assent safeguards, comparing alerts against caregiver-scored NCAPC or DisDAT assessments.

The design prioritizes comfort, adaptability to individual sensory needs (a soft strap, no screen or buttons, no vibration on the wearer, an outward-facing dim indicator), usability, and protection of sensitive health data.

**Future direction.** In later versions, nanomaterial-based flexible sensors (for example, graphene-based films) could allow a thinner, softer skin patch that is more comfortable for people with sensory sensitivities. This is an active research area and is not part of the current concept; its feasibility would need to be assessed before any use.

## How it differs from existing approaches

| Approach | Strength | Gap this project addresses |
|---|---|---|
| Observational scales (DisDAT, NCCPC-R, NCAPC, PAIC-15, PADS) [1-5] | Validated, trusted by clinicians | Manual and intermittent; nothing watches between checks |
| Smartphone facial-analysis apps (for example, PainChek) [10] | Structured, documented point-of-care assessment | Spot checks: a caregiver must first suspect pain and scan the face |
| General consumer wearables | Continuous data | Population thresholds, not designed for this group, no caregiver workflow |
| **This project** | Continuous, personal baseline, on-device, caregiver-in-the-loop | Tells staff when to use the scales, rather than replacing them |

## Who benefits

The intended beneficiaries are individuals who cannot reliably express pain, as well as their caregivers and care providers in residential and disability care centres, hospitals and rehabilitation units, and later supported home care. The long-term goal is to support earlier recognition of possible pain-related changes and improve continuity of observation and documentation.
