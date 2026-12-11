# Smart Pain Indicator

A concept and software prototype: a soft wristband that learns a person's own normal (heart rate, HRV, skin temperature, activity) and alerts caregivers to a change that may indicate pain in people who cannot say "it hurts". An upper-chest patch is the planned alternative for people who remove wrist devices. It does not measure or diagnose pain: it tells caregivers when to check, using validated observational scales.

## Contents

- **1_Video:** concept video
- **2_Device_Images:** expected device views, exploded configuration and system flow (concept illustrations)
- **3_Prototype:** software prototype on simulated data, a demo page (open `PainWatch_Demo.html` in a browser) and figures. The code is in `PainWatch_Prototype.zip`.
- **4_Docs:** the full project description (`1_DESCRIPTION_full.md`) and the references (`2_REFERENCES.md`)
- **5_Presentation:** the pitch deck (`.pptx`, and a `.pdf` that opens in the browser)

## Prototype result (simulated data, 20 held-out virtual people, 88 pain-like events)

| Method | Pain-like events caught | Quiet-time false alarms per day |
|---|---|---|
| Personal baseline (on-device), L2 or higher | **80%** (median delay 10 minutes) | **0.52** |
| One threshold for all, tuned | 16% | 0.53 |
| One threshold for all, textbook (HR > 100 or HRV < 20) | 47% | 5.2 |

![Prototype comparison](3_Prototype/fig_comparison.png)

## Limitations

- The data are simulated, so there is no clinical evidence yet.
- The signals cannot separate pain from anxiety or fever on their own; the caregiver's check and notes do that.
- Nothing has been built in hardware yet.
