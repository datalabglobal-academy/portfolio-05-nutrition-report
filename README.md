# Project 5: Which children are most at risk?

Take a nutrition survey from raw measurements to a four-page policy brief. This is the final project, and it uses everything you learned in the first four.

**Data Lab Global · Data Literacy Academy · Portfolio track**

> **The data are synthetic.** They imitate Gambian patterns, but no real child or household is in them. They are not official statistics and must not be quoted as such.

## Try it first: 45 minutes, Excel only

New to data work? Start here. Check 20 children against the WHO height limits, and decide which of two villages needs help first. You need no coding.

1. Click **`try_it_first.xlsx`** in the list of files above.
2. Click the **download** button (the arrow pointing down) at the top right of the page that opens.
3. Open the file in Excel on a computer. If a yellow bar appears at the top, click **Enable Editing**.

The answers are on the last sheet. If you enjoy it, the full project is below. It needs Python or R.

**Want to learn this with a teacher?** Write to [datalabglobal2023@gmail.com](mailto:datalabglobal2023@gmail.com) and ask about our courses.

## The situation

A new nutrition programme can start in only a few places. The minister asks: *which young children are most at risk of stunting, and where should support go first?*

Children were weighed and measured by 20 people in 10 teams. **Not all of them measured well.** What you do about that will change your answer.

## The data

| File | Contents |
| --- | --- |
| `data/children.csv` | 4,780 children under five: dates, heights and who measured them |
| `data/households.csv` | Their households, with area and wealth group |
| `data/measurer_test.csv` | A test before fieldwork: each measurer and a supervisor measured the same children |
| `data/who_height_for_age.csv` | The WHO table for turning a height into a z-score |
| `data/codebook.csv` | What each column means |

## What you need

- **Python** (`pip install -r requirements.txt`) **or R** (`install.packages(c("survey", "IRkernel"))`), with Jupyter
- **Word**, or another program that opens `.docx` files

## Your tasks

1. **Plan.** Complete `templates/analysis_plan.docx` before you open the data. One page.
2. **Check the measurements.** Look for rounded ages, rounded heights, impossible values and measurers who read too high or too low.
3. **Calculate height-for-age z-scores**, following the rules in the notebook.
4. **Estimate stunting** for 24 groups, with 95% intervals.
5. **Test your decision.** Show how the results change with and without your correction.
6. **Write the brief** in `templates/policy_brief.docx`. Four pages at most, for a reader who is not a statistician.
7. **Present it** in ten minutes, with no more than six slides.

Start with `notebooks/starter_python.ipynb` or `notebooks/starter_R.ipynb`.

**Check yourself:** 4,532 children have a usable z-score if you leave nobody out for poor measurement. Before any correction, 20.0% of them are stunted, using the weights.

## What to hand in

- [ ] The analysis plan
- [ ] Your notebook, which runs from top to bottom without errors
- [ ] `outputs/results.csv`, with 24 rows
- [ ] `outputs/findings.csv`, with 7 answers
- [ ] The policy brief, four pages at most
- [ ] Your slides

## How it is marked

| Criterion | Marks |
| --- | --- |
| Correct results | 30 |
| Data quality | 20 |
| Reproducibility | 20 |
| Communication: the brief and the presentation | 20 |
| Your own question | 10 |

## Before you publish your copy

- Rewrite this README in your own words: question, data, method, findings and limits.
- Keep "Synthetic training data, not official statistics" on the brief and the slides.
- Say where you used AI tools, and be ready to explain every line of code.

## Licence

© 2026 Lamin L. Dibba, Data Lab Global. Free to use and adapt with credit, but not for commercial purposes, under [CC BY-NC 4.0](LICENSE.md). Keep the licence file and the credit in your copy. The work you add is your own. The WHO table is not covered by this licence.

Questions: [datalabglobal2023@gmail.com](mailto:datalabglobal2023@gmail.com)
