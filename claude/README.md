# Pima classification

This project trains and compares a random forest and an XGBoost booster on the MLNN diabetes workbook. Everything happens in one notebook, pima_classification.ipynb. It reads the raw spreadsheet cells, audits blanks, marker tokens and converted text, builds group aware stratified splits, fits default and randomly searched models, draws the charts and writes a strict JSON summary.

Keep the workbook in a folder named data that sits beside the folder holding the notebook. The notebook reads it as ../data/MLNN_assignment_data_2026A.xlsx and stops with a clear message if the file is not there. Figures are saved at 300 dots per inch in a charts folder next to the notebook, and results_summary.json is written next to the notebook as well.

Install the packages with Python 3.

```
python3 -m pip install -r requirements.txt
```

Run the whole notebook in place from the folder that holds it.

```
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=python3 pima_classification.ipynb
```

Duplicate rows stay in the data and count toward every class ratio. Rows that share the same raw values and stored types form one group, and a group always moves as a unit. Seed 719 drives one random stream that draws the 81 to 19 cut, then the 68 to 32 cut, then a validation slice of 20 percent taken from the groups present in both training sets. No test set, fit set, search fold or out of fold prediction ever contains a validation group.

Main fits use each library's default number of trees. Separate refits with 50 trees or rounds, identical otherwise, exist only to draw the learning curves on the validation slice. In the preprocessing, the missing value flags are computed first, before the imputer is fitted or applied, and only the imputed measurements are scaled.

The model used for the importance chart and the age error chart is chosen per cut by cross validated balanced accuracy on that cut's training folds alone. For the chosen model the notebook also reports out of fold error counts and rates by age group on the cut's fit set, which never includes the validation slice.

Spreadsheet rows 15 and 91 hold the impossible ages 500 and minus 25. Each is a single record group. Both are training rows in cut A and in cut B, so both sit in the intersection of the two training sets, and both were drawn into the shared validation slice. Neither appears in either test set, either fit set, any search fold or any out of fold prediction. Their masked age group therefore shows records only in the validation panel of the age error charts, and its out of fold and test rates are reported as null.
