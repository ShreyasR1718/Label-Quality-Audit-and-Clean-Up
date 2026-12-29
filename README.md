# Task 3: Label Quality Audit and Clean-Up

## Project Overview
This project analyzes textile defect image annotations to evaluate label quality, inspector agreement, and common labelling mistakes.

## Objectives
- Compare labels from three inspectors (A, B, and C).
- Calculate unanimous agreement and disagreement percentages.
- Compare inspector labels with majority-vote labels.
- Review 10 difficult images and assign labels with reasons.
- Recommend a quality rule to improve labelling consistency.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- Matplotlib
- Pillow

## Key Results
- Total images reviewed: 450
- Unanimous agreement: 309 images (68.67%)
- Disagreement: 141 images (31.33%)

### Inspector Agreement with Majority
| Inspector | Agreement |
|---|---:|
| A | 98.44% |
| B | 87.33% |
| C | 67.33% |

## Conclusion
The audit highlights confusion between stains and normal lighting variations, as well as difficulty distinguishing slubs from broken threads. Following consistent visual inspection rules can improve annotation quality and reduce disagreements.

## Notebook
The complete analysis, visual reviews, calculations, and recommendations are available in the Jupyter Notebook in this repository.
