# ColoMARK — Introduction to Machine Learning

Materials for the 2.5-hour hands-on machine-learning session delivered by
**Maryam Abbasi** (CIAC-PLDIS, Polytechnic University of Santarém) at the
**T9.2 Workshop – Causal Inference + AI in Clinical Research** of the
**ColoMARK Marie Skłodowska-Curie Doctoral Network** (Horizon Europe, grant
agreement 101072448), online, **6 November 2026**.

The workshop was organised by the network with Dr David Hughes and
Dr Neil Daniel (Molecular Epidemiology of Cancer Group, School of Biomolecular
and Biomedical Science, University College Dublin). The audience was the
network's 11 doctoral candidates, most in the final year of their PhD in
colorectal cancer and liquid-biopsy research; only a few had used machine
learning before.

---

## Files

| File | Content |
| --- | --- |
| `ColoMARK_Intro_to_ML_Student.ipynb` | Participant notebook (76 cells). Exercises are left for the participants to complete. |
| `README.md` | This file. |

Both notebooks are shipped **without stored outputs**, so participants see the
results appear as they run the cells.

---

## Running the notebook

### Google Colab (used in the session)

1. Open `colab.research.google.com` → *GitHub* tab → paste this repository's URL.
2. Open `ColoMARK_Intro_to_ML_Student.ipynb` and choose *Copy to Drive* to get an
  editable copy.
3. Nothing to install: every package used is pre-installed in Colab.

### Locally

```bash
pip install numpy pandas matplotlib scikit-learn jupyterlab
jupyter lab
```

---

## Requirements

| Package | Minimum | Verified on |
| --- | --- | --- |
| Python | 3.9 | 3.13.18 |
| numpy | 1.24 | 2.5.3 |
| pandas | 2.0 | 3.0.5 |
| matplotlib | 3.7 | 3.11.2 |
| scikit-learn | 1.3 | 1.9.1 |

scikit-learn ≥ 1.3 is the real constraint (`OneHotEncoder(drop="if_binary")`
inside a `ColumnTransformer`). Colab's current defaults satisfy everything above.

**No internet access is needed** — no downloads, no external data, no API calls.
The notebook runs offline from a clean kernel.

---

## The data

All exercises use a **synthetic** colorectal liquid-biopsy dataset generated
inside the notebook by `make_colomark_data()` — no CSV, no download, identical
numbers for everyone via `RANDOM_STATE = 42`.

240 patients, 13 candidate predictors, 26.2% cases (63 events — about 4.8 events
per predictor, deliberately realistic for this field). The data are built to
contain the teaching problems: missing values (`cea_ng_ml` 40, `crp_mg_l` 25),
class imbalance, three uninformative technical columns, a subgroup of
"low-shedder" cancers that look like controls, and one leaky variable
(`days_to_colonoscopy`) used for the leakage demonstration in Part 6.

**It contains no real patients and no validated biomarkers.** Variable names are
realistic so the workflow feels familiar; the values are simulated. No result
produced is clinical evidence.

For follow-up practice with real data, the **Breast Cancer Wisconsin Diagnostic**
dataset ships with scikit-learn (`sklearn.datasets.load_breast_cancer`). It is
clean, complete and nearly separable, so it teaches the mechanics well and the
pitfalls badly — which is why the session does not use it.

---

## Programme — 150 minutes (13:30–16:00 GMT)

| #   | Part | Min |
| --- | --- | --- |
| 1   | Introduction — what ML can and cannot answer; prediction vs explanation | 15  |
| 2   | Research question and data — outcome and predictors, small samples, high-dimensional data | 20  |
| 3   | Hands-on workflow — inspecting data, missing values, train/test split, baseline logistic regression | 35  |
| 4   | Individual exercise | 10  |
| 5   | Model evaluation — confusion matrix, sensitivity/specificity, ROC-AUC, why accuracy misleads | 30  |
| 6   | Common pitfalls — data leakage, class imbalance, overfitting, cross-validation, external validation | 25  |
| 7   | Group exercise — critiquing a mock liquid-biopsy study | 15  |

The session was run as guided live coding with regular chat check-ins, one
individual exercise and one group exercise.

---

## Scope and limitations

- A single train/test split is used throughout as a teaching simplification; it
  is not a validation strategy, and the notebook says so.
- Nested cross-validation is mentioned but not taught.
- Calibration is named as a gap in the metrics discussion but not demonstrated.
- Exact third decimal places may shift with numpy/scikit-learn versions; the
  conclusions do not depend on them.

---

*All data is synthetic. Nothing in these materials constitutes clinical evidence
or supports any diagnostic or treatment decision.*
