# Data source

The Medical Cost Personal Datasets collection was shared by Miri Choi on Kaggle and is based on teaching data associated with Brett Lantz's *Machine Learning with R*.

- Original listing: https://www.kaggle.com/datasets/mirichoi0218/insurance
- Download mirror used for analysis: https://github.com/krish1407/Medical-Cost-Personal-Datasets/blob/master/insurance.csv
- Kaggle license label: Database: Open Database; Contents: Database Contents.

The CSV is intentionally not committed. Save an authorized copy as `data/insurance.csv` or run the notebook to download the linked public copy. The notebook prints the input checksum to help validate provenance.

| Column | Meaning |
|---|---|
| age | Age of beneficiary, years |
| sex | Recorded sex, binary categories in original data |
| bmi | Body mass index |
| children | Number of dependents |
| smoker | Recorded smoking status |
| region | US region |
| charges | Individual billed medical insurance charges (target) |

Reporting period, currency specification and sampling method are not independently established. No claim is made that the records are representative or clinically validated. Raw records and row-level model predictions are excluded from the repository.

SHA-256 of analyzed CSV: `388eff679557d08ac19f463d025de5e0b4adc482537c8456d19934d78621fd47`.
