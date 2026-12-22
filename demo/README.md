# Local demo

I use this Streamlit app to compare the thesis model with the later V2DB model. The interface is in Turkish. It reads the saved models and results without retraining.

From the repository root, use a separate environment for the demo. Its pandas version differs from the pipeline requirements.

```bash
python3.12 -m venv .demo
source .demo/bin/activate
python -m pip install -r demo/requirements.txt
streamlit run demo/app.py
```

On Windows, use `py -3.12 -m venv .demo` and activate it with `.demo\Scripts\Activate.ps1` in PowerShell. Open <http://localhost:8501>. The first run prepares the V2DB labels and caches them. The [Streamlit settings](../.streamlit/config.toml) limit access to localhost and turn off usage statistics.

## What each tab shows

- **Formül tahmini** compares scores, decisions and dataset labels. The app reduces each formula with pymatgen and builds features in the order stored in each model’s metadata. It skips a model if an element is missing from its feature list. Conflicting V2DB labels are marked separately.
- **Adaylar** filters the [thesis results](../results/legacy/novel_candidates.csv) by element. The 377 rows marked `Very High` scored at least 0.95. The histogram shows the filtered scores. Select *Yeniden hesapla* to score all 1 472 saved formulas again and see the largest absolute difference.
- **Model kartı** shows the [held-out elements and rule comparison](../results/grouped_validation.json), test metrics, confusion matrices and feature importance. The V2DB labels are predictions, so a high test score measures agreement with those labels.

## Model files

The app loads the thesis model from `models/legacy_hybrid/` and the later model from `models/` with scikit-learn 1.7.2. Only load trusted joblib files. Both models use element fractions and the reduced atom count. For example, MnFeBr3 has fractions 0.2, 0.2 and 0.6 and five atoms. The thesis model uses 64 features and the later model uses 52.
