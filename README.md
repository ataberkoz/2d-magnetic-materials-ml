# Composition-only screening of magnetic 2D materials

[![tests](https://github.com/eigen-ml/2d-magnetic-materials-ml/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/eigen-ml/2d-magnetic-materials-ml/actions/workflows/tests.yml)

This is my undergraduate thesis at Ankara University (2026). My advisor was Yeşim Moğulkoç. I trained a gradient boosting classifier that predicts from the chemical formula alone whether a 2D material is magnetic. The model sees only the element fractions and the atom count of the reduced formula, not the crystal structure. I then used it to score generated formulas that were not in the data. I used these scores to rank candidates for later DFT calculations.

## Thesis result

| | |
| --- | --- |
| Data | 141 171 compositions from C2DB and V2DB, 14 601 magnetic |
| ROC-AUC (20% test split) | 0.986 |
| Recall | 0.906 |
| Precision | 0.756 |
| Candidates | 377 new formulas with a score of 0.95 or higher |
| Checked with DFT | None. The 377 are unverified candidates. |
| Version | tag [`thesis-2026`](https://github.com/eigen-ml/2d-magnetic-materials-ml/tree/thesis-2026) |

<img src="figures/legacy/fig3_discovery_results.png" width="80%" alt="Score distribution and candidate counts of the thesis screening">

## What the re-check shows

After the thesis I redid the work with stricter rules: V2DB only, a separate validation split for choosing the threshold, and two harder tests. 127 024 compositions remain after removing 2 231 formulas whose structures disagree on the label. The two harder tests are the main result.

For each element, I set aside all compositions containing it for testing and trained on the rest. For V, Cr, Mn, Fe, Co and Ni, recall drops to between 1% and 33%. The model does not flag magnetism that comes from an element it has not seen.

| Held-out element | Test compositions | Magnetic share | ROC-AUC | Recall | Precision |
| --- | --- | --- | --- | --- | --- |
| V | 6 190 | 15% | 0.987 | 0.231 | 1.000 |
| Cr | 8 673 | 18% | 0.942 | 0.137 | 1.000 |
| Mn | 18 644 | 41% | 0.878 | 0.014 | 1.000 |
| Fe | 16 093 | 10% | 0.984 | 0.192 | 1.000 |
| Co | 12 960 | 12% | 0.986 | 0.199 | 1.000 |
| Ni | 16 445 | 6% | 0.997 | 0.333 | 1.000 |
| Cu | 6 066 | 3% | 0.999 | 0.965 | 0.734 |
| Ti | 10 845 | 2% | 0.998 | 0.913 | 0.752 |

The rule "contains V, Cr, Mn, Fe, Co or Ni" misses just 2 of the 9 772 magnetic compositions, but only 14% of what it flags is magnetic. The model finds 94% of them with 95% precision, so it learns more than "has a magnetic metal".

| Evaluation | ROC-AUC | Recall | Precision |
| --- | --- | --- | --- |
| Rule: "contains V, Cr, Mn, Fe, Co or Ni" | – | 1.000 | 0.137 |
| Model, test split (20%, threshold chosen on validation) | 0.999 | 0.943 | 0.949 |

The test ROC-AUC of 0.999 reflects how closely my model matches the predictions used as V2DB labels. It does not show that composition alone explains magnetism.

So the model is useful for ranking compositions made of elements it has seen, and not for new magnetic elements. The thesis and re-check numbers use different data and test setups, so they should not be compared directly.

## Details

### Thesis version

I combined C2DB and V2DB into 141 171 compositions. I used an 80/20 train/test split and a decision threshold of 0.5. F1 on the test split is 0.824 and accuracy 0.960.

I generated 2 528 formulas from fixed element lists, excluded 492 already in the data and scored the remaining 2 036. 1 472 scored above 0.5 and 377 scored 0.95 or higher. None of them has been checked with DFT. All 377 are in [`results/legacy/novel_candidates.csv`](results/legacy/novel_candidates.csv), in the rows with `confidence` set to `Very High`.

<details>
<summary>Top 50 thesis candidates (unverified)</summary>

Same order as Appendix Table A.1 of the thesis, from [`results/legacy/dft_candidates.csv`](results/legacy/dft_candidates.csv). Scores go from 0.9993 down to 0.9973. They are uncalibrated model scores, not probabilities, and none of these compositions has been checked with DFT.

| 1–10 | 11–20 | 21–30 | 31–40 | 41–50 |
| --- | --- | --- | --- | --- |
| 1. Mn<sub>2</sub>CrBr<sub>4</sub> | 11. Mn<sub>2</sub>CrS<sub>4</sub> | 21. Mn<sub>2</sub>FeF<sub>4</sub> | 31. Mn<sub>2</sub>VTe<sub>4</sub> | 41. MnCrCl<sub>3</sub> |
| 2. Mn<sub>2</sub>CrCl<sub>4</sub> | 12. Mn<sub>2</sub>VCl<sub>4</sub> | 22. CrFeBr<sub>3</sub> | 32. Mn<sub>2</sub>CoF<sub>4</sub> | 42. Mn<sub>2</sub>VS<sub>4</sub> |
| 3. Mn<sub>2</sub>CrI<sub>4</sub> | 13. Mn<sub>2</sub>CrTe<sub>4</sub> | 23. MnFeBr<sub>3</sub> | 33. Fe<sub>2</sub>CoI<sub>4</sub> | 43. Cr<sub>2</sub>FeO<sub>4</sub> |
| 4. Mn<sub>2</sub>CrF<sub>4</sub> | 14. Mn<sub>2</sub>FeBr<sub>4</sub> | 24. Fe<sub>2</sub>CoBr<sub>4</sub> | 34. CrFeCl<sub>3</sub> | 44. Fe<sub>2</sub>CoO<sub>4</sub> |
| 5. Mn<sub>2</sub>FeO<sub>4</sub> | 15. MnCrBr<sub>3</sub> | 25. Mn<sub>2</sub>CoO<sub>4</sub> | 35. Mn<sub>2</sub>FeTe<sub>4</sub> | 45. Mn<sub>2</sub>CoS<sub>4</sub> |
| 6. Mn<sub>2</sub>CrO<sub>4</sub> | 16. Mn<sub>2</sub>VBr<sub>4</sub> | 26. FeCoCl<sub>3</sub> | 36. Cr<sub>2</sub>FeCl<sub>4</sub> | 46. MnFeO<sub>3</sub> |
| 7. Mn<sub>2</sub>FeCl<sub>4</sub> | 17. Cr<sub>2</sub>CoCl<sub>4</sub> | 27. Mn<sub>2</sub>CoBr<sub>4</sub> | 37. Mn<sub>2</sub>NiCl<sub>4</sub> | 47. MnCoBr<sub>3</sub> |
| 8. Mn<sub>2</sub>FeI<sub>4</sub> | 18. FeCoBr<sub>3</sub> | 28. V(CrCl<sub>2</sub>)<sub>2</sub> | 38. Mn<sub>2</sub>VI<sub>4</sub> | 48. Mn<sub>2</sub>NiO<sub>4</sub> |
| 9. Mn<sub>2</sub>CoCl<sub>4</sub> | 19. Mn<sub>2</sub>FeS<sub>4</sub> | 29. Fe<sub>2</sub>CoF<sub>4</sub> | 39. CrCoBr<sub>3</sub> | 49. MnCoCl<sub>3</sub> |
| 10. Fe<sub>2</sub>CoCl<sub>4</sub> | 20. Mn<sub>2</sub>NiBr<sub>4</sub> | 30. Mn<sub>2</sub>CoI<sub>4</sub> | 40. MnFeCl<sub>3</sub> | 50. Cr<sub>2</sub>FeBr<sub>4</sub> |

</details>

Model, data and results of this version are kept unchanged under `models/legacy_hybrid/`, `data/legacy_hybrid/` and `results/legacy/`.

### Notes on the re-check

Grouping the folds by chemical system hardly changes the result: 5-fold CV split this way gives recall 0.939 and precision 0.954, close to the test split. V2DB has 76 925 distinct element sets and at least half of them contain a single composition, so this split ends up close to a random one.

Mn alone takes about half of the feature importance. Feature importance here is impurity based. It shows what the model uses, not a physical mechanism.

<p>
  <img src="figures/eval_roc.png" width="48%" alt="ROC curves for the test split, grouped CV and leave-element-out cases">
  <img src="figures/eval_leave_element_out.png" width="50%" alt="ROC-AUC and recall for each held-out element">
</p>
<p>
  <img src="figures/eval_confusion_matrix.png" width="62%" alt="Confusion matrices for the test split and the grouped CV">
  <img src="figures/eval_feature_importance.png" width="36%" alt="Top 15 feature importances">
</p>

### Pipeline (re-check)

The preparation and training scripts on both `main` and `thesis-2026` use V2DB alone. For the original combined data and model, see [the archived files](DATASET_NOTES.md#checked-in-hybrid-derived-artefacts).

```text
V2DB CSV (formula, prototype, magnetic label)
  -> schema and label checks, reduce formulas with pymatgen
  -> drop formulas whose prototypes disagree on the label (2 231 removed)
  -> features: elemental fractions + reduced-formula atom count (52 features)
  -> stratified split 64 / 16 / 20 (train / validation / test)
  -> class-weighted GradientBoostingClassifier (scikit-learn)
  -> choose threshold on validation, evaluate once on test
  -> random, chemical-system grouped and leave-one-element-out CV
  -> score a small enumerated set of compositions not in V2DB
```

### Repository layout

```text
scripts/02_prepare_data.py        clean V2DB, build consensus labels
scripts/03_train_model.py         train, pick threshold, evaluate on test
scripts/04_discover.py            score enumerated compositions
scripts/05_grouped_validation.py  random / grouped / leave-element-out CV
figures/05_visualize.py           dataset and screening figures (fig1-fig5)
figures/06_evaluation_figures.py  ROC, confusion matrix, leave-element-out (eval_*)
models/                           current model, threshold and metadata
results/                          CV summaries and screening outputs
tests/                            pytest suite (runs in CI)
*/legacy*                         artefacts of the thesis version
```

### Reproducing

Python 3.10+.

```bash
git clone https://github.com/eigen-ml/2d-magnetic-materials-ml.git
cd 2d-magnetic-materials-ml
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python scripts/02_prepare_data.py        # ~10 s
python scripts/03_train_model.py         # ~30 s
python scripts/05_grouped_validation.py  # 18 model fits, ~1.5 min on 12 cores
python scripts/04_discover.py
python figures/05_visualize.py
python figures/06_evaluation_figures.py

python -m pytest -q
```

The committed `models/model.joblib` was trained with scikit-learn 1.7.2. joblib files are pickles, so only load models you trained yourself or trust.

### Local demo

[Install the demo dependencies](demo/README.md), then run `streamlit run demo/app.py`.

### Optional

I also included a [FastAPI service](api/main.py) with [Docker and Caddy setup instructions](deploy/README.md).

### Screening output (re-check)

`scripts/04_discover.py` builds 2 528 binary and ternary formulas from fixed element lists, removes the 212 that already exist in V2DB and scores the remaining 2 316 with the re-check model. 432 pass its threshold (0.654) and 239 of them score 0.95 or higher. These are not the thesis 377. The model and the reference data are different, and 432 uses a lower cutoff than 0.95. The top 50 are in `results/candidate_shortlist.csv`; the full list of 432 is written to `results/screened_candidates.csv`, which is not committed. These are compositions to look at with a structure-aware method, not new materials. No crystal structure, stability or charge balance is checked.

### Limitations

- The target is the V2DB magnetic label, which is itself an ML prediction trained on C2DB data, not a DFT calculation done here.
- Composition-only features ignore structure, coordination, oxidation state, magnetic configuration and spin–orbit coupling.
- Removing formulas with conflicting labels across prototypes gives a cleaner target but narrows the question.
- Scores are not calibrated, and the model does not generalise to unseen magnetic elements.

### Data and license

The [MIT license](LICENSE) covers my code and documentation. C2DB, V2DB and their derived files have separate terms. I could not verify the license of the original C2DB extract. See [DATASET_NOTES.md](DATASET_NOTES.md) for sources, checksums and reuse terms.

- S. Haastrup et al. (2018), [The Computational 2D Materials Database](https://doi.org/10.1088/2053-1583/aacfc1), *2D Materials* 5, 042002.
- M. C. Sorkun, S. Astruc, J. M. V. A. Koelman, S. Er, *V2DB: Virtual 2D Materials Database*, Harvard Dataverse (2020), [doi:10.7910/DVN/SNCZF4](https://doi.org/10.7910/DVN/SNCZF4).
- M. C. Sorkun et al., "An artificial intelligence-aided virtual screening recipe for two-dimensional materials discovery", *npj Computational Materials* 6, 106 (2020), [doi:10.1038/s41524-020-00375-7](https://doi.org/10.1038/s41524-020-00375-7).

## Contact

Ata Berk Öztürk · ataberkozturk5a@gmail.com
