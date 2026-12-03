# TV Show Segmentation for a Streaming Catalogue

**K-Means vs Hierarchical Clustering on a public streaming-catalogue snapshot**

Author: **Harsh Bhawani**

---

## Overview

A streaming catalogue has about 2,400 TV shows and no trusted tags. This project asks three questions:

1. Do the TV shows fall into a few natural groups when only numbers are used (no labels, no genre tags)?
2. How many groups make sense, and what are they?
3. Do two different methods agree, and which groups can be trusted?

The groups are built with **unsupervised learning**, using two methods: **K-Means** and **Ward hierarchical (agglomerative) clustering**.

> **Data note:** the dataset is a public snapshot of what a catalogue *listed*, not what anyone *watched*. The groups are patterns in five columns, not "true categories", and they are not something Netflix uses.

## Dataset

- File: `netflix_titles.csv` (7,787 titles, public Netflix titles dataset snapshot)
- Used: the **2,410 TV shows** only (2,408 after dropping 2 shows with no age rating)
- The CSV is not included in this repository. Download it from the public source and place it next to the notebook (see *How to run*).

## Features used

| Feature | How it is built |
|---|---|
| `seasons` | number taken from `duration` (e.g. "4 Seasons" becomes 4) |
| `release_year` | taken from the file |
| `maturity` | age rating mapped to 0 = kids, 1 = parental guidance, 2 = teens, 3 = adults |
| `n_genres` | number of commas in `listed_in`, plus one |
| `n_countries` | number of commas in `country`, plus one (missing counts as 1) |

Genre tags are **never** used to build the groups. The "Kids' TV" tag is used only afterwards, to help name them. All five columns are standardised (StandardScaler) before clustering.

## Method

| Step | What is done |
|---|---|
| Task 1 | Prepare the data. Run K-Means without scaling to show that the column with the widest spread dominates, then scale. |
| Task 2 | Elbow table for k = 1 to 8, K-Means with k = 4, a profile table and a Kids' TV share per group. |
| Task 3 | Ward dendrogram on a 40-show sample, then Ward clustering on all shows, cross-tabulated against K-Means. |
| Task 4 | Re-run K-Means without `n_countries` and write a recommendation. |

Settings: `random_state=42`, `n_init=10`, Ward linkage, k = 4 throughout.

## Key results (k = 4)

**K-Means groups**

| Group | Shows | Seasons | Release year | Maturity | Genres | Countries | Kids' TV % | Reading |
|---|---|---|---|---|---|---|---|---|
| 0 | 1,586 | 1.4 | 2017.0 | 2.5 | 2.6 | 1.1 | 0.9 | Recent general / adult-oriented shows |
| 1 | 596 | 1.7 | 2016.0 | 0.5 | 1.6 | 1.1 | 58.9 | Children's and family shows |
| 2 | 160 | 6.3 | 2010.4 | 2.1 | 2.2 | 1.1 | 8.8 | Long-running shows |
| 3 | 66 | 2.0 | 2013.9 | 1.2 | 2.0 | 3.5 | 51.5 | International family / children's shows |

**Other findings**

- **Scaling matters:** unscaled K-Means groups are driven mainly by `release_year`, which has the widest spread (std 5.67 vs 1.60 for seasons).
- **Elbow:** inertia falls gradually from 12,040 (k = 1) to 3,936 (k = 8); there is no sharp corner, so k = 4 is a judgement call.
- **Method agreement:** K-Means group 3 matches the Ward group almost exactly (65 of 66 shows, 98.5%). Group 0 is fuzzier (70.6% land in one Ward group).
- **Hierarchical tree:** the last join on the 40-show sample is at height 9.38.
- **Dropping `n_countries`:** K-Means sizes change only slightly, from 1,586 / 596 / 160 / 66 to 1,594 / 593 / 162 / 59.

## What the groups cannot tell you

The data has no viewing history, so the groups say nothing about popularity or what viewers prefer. They describe catalogue metadata only.

## Repository contents

```
.
├── tv_shows_grouping_project.ipynb   # full notebook, run top to bottom
└── README.md
```

## How to run

**Google Colab (easiest)**

1. Open the notebook in Colab.
2. Upload `netflix_titles.csv` using the file panel on the left.
3. Choose *Runtime → Restart and run all*.

**Locally**

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install pandas numpy scikit-learn scipy matplotlib jupyter
# place netflix_titles.csv in this folder, then:
jupyter notebook tv_shows_grouping_project.ipynb
```

Libraries: pandas, NumPy, scikit-learn, SciPy, Matplotlib. No paid or account-gated services are needed.

## Reproducibility

Fixed seed (`random_state=42`) and `n_init=10` for every K-Means run. The notebook includes PASS/FAIL checks against reference numbers from the project brief.

## Acknowledgements

Built as a project for a clustering workshop. The Netflix titles dataset is a public snapshot; Netflix is only the setting for the decisions.
