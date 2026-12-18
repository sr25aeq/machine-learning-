README

This notebook is an untested draft.

Save the notebook as pima_classification.ipynb. Place the workbook named MLNN_assignment_data_2026A.xlsx in the sibling folder named data. Run the notebook from its own folder.

The notebook preserves every populated record and uses the complete raw cell signature as its group identifier. It writes the raw cell audit, parsed text flags, row memberships, age error tables, results summary, and charts in the notebook folder. Charts are saved in the charts folder at 300 dots per inch.

The shared curve validation set is excluded from both main fits, both outer tests, and all out of fold predictions. Each curve point uses the whole applicable main fit pool and changes the number of trees or boosting rounds. Featured errors are selected using training cross validation. The outer test sets overlap, so comparisons between cuts are not independent.

The recorded split places Excel row 15 in the main fit of both cuts, with fold 3 for the 81/19 cut and fold 4 for the 68/32 cut. Excel row 91 is in the main fit of both cuts, with fold 2 for the 81/19 cut and fold 1 for the 68/32 cut. Fold numbering starts at zero.

Execute with:

jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=python3 pima_classification.ipynb
