# CareSignal AI

An AI-assisted research prototype by Tasnem Islam Prome, exploring explainable care-note review and handover support for home-care professionals.

## Run the demo

Open `index.html` in a web browser. All HTML, CSS, JavaScript, fictional data and model code are self-contained. No installation, API key or server is required.

To publish on GitHub Pages, upload both files to the root of a public repository, then select Settings > Pages > Deploy from a branch > main > / (root) and save.

## Prototype scope

- Four fictional scenarios, with changed and missing observations visible alongside original fictional notes.
- Logistic regression trained on 180 generated cases and evaluated on 60 separate generated cases; 60/60 artificial labels matched.
- Deterministic handover summary download, with source evidence and human-review reminder.
- Missing data are identified separately. Free-text extraction is not implemented.

The test labels are defined artificially, closely related to the model inputs. Results are not evidence of clinical accuracy, fairness, or effectiveness. This demo must not be used for actual patient care or to replace established escalation procedures. No real patient records, diagnoses or treatment advice are included.
