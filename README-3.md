# CareSignal AI

**Explainable AI for evidence-linked home-care handovers**

**Tasnem Islam Prome** | Applied Computing | AI-assisted research prototype

[Live interactive demo](https://tasnem-tech.github.io/CareSignal-AI/) | [Source code](https://github.com/tasnem-tech/CareSignal-AI)

## Overview

CareSignal AI combines frontline care experience and Applied Computing research to explore how machine learning can help home-care professionals identify patterns of recorded change, missing information and relevant source evidence across shifts.

## Explore the fictional scenarios

![Animated illustration of four fictional CareSignal scenarios](caresignal-scenarios.gif)

*Illustration based on actual outputs of the research prototype. All observations are fictional.*

## How it works

![Animated illustration of the CareSignal evidence-linked workflow](caresignal-workflow.gif)

The prototype uses manually structured observations, a logistic regression classifier, a separate missing-data gate, visible source evidence and a downloadable handover draft. Free-text extraction is not implemented.

## Technical results

![Animated illustration of the synthetic testing results](caresignal-evaluation.gif)

| Measure | Result |
|---|---:|
| Synthetic training cases | 180 |
| Separate synthetic test cases | 60 |
| Matched artificial labels | 60 / 60 |
| Fictional demonstration scenarios | 4 |

The generator defines the labels from patterns closely related to model inputs. These results do **not** establish clinical accuracy, fairness, efficacy or generalisation.

## Technology

HTML · CSS · JavaScript · Logistic regression · GitHub Pages

## Run the demo

Open the [live demo](https://tasnem-tech.github.io/CareSignal-AI/) or download and open `index.html` in a browser. No installation, API key or backend server is required.

## Responsible AI

The prototype uses fictional data, retains source evidence, explicitly identifies unknown observations and supports human review. No diagnosis, clinical advice or autonomous decisions are provided. No real patient records are processed.

## Future work

- Independent evaluation and broader synthetic tests.
- Natural language processing and accessibility.
- Fairness and robustness assessment.
- Care-professional feedback and appropriate clinical governance.

## Project status

Research prototype submitted to the NeuraViz AI Challenge 2026–27.

**Research and demonstration only.** This tool is not clinically validated and must not be used for actual patient care or to replace existing care and escalation procedures.
