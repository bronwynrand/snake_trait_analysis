# Exploring Biological Traits Associated with Venomous Status in Snakes

This project was completed as part of the individual project assessment for the Data Science and Machine Learning module in the first year of the SWBio Doctoral Training Partnership (DTP).

The project uses Python to investigate morphological, ecological and geographical characteristics associated with venomous status in snakes. Exploratory data analysis and a Random Forest classification model were used to investigate patterns in the publicly available ReptTraits dataset.

### Requirements

---

1. Python
   - Developed and tested using Python 3.9.
2. Jupyter Notebook
   - Used to run the analysis and display the results.
3. Python libraries
   - pandas
   - numpy
   - matplotlib
   - seaborn
   - scikit-learn
   - openpyxl

All required Python libraries are listed in `requirements.txt` and can be installed using:

`python -m pip install -r requirements.txt`


### Project Structure

The repository is organised as follows:

```text
snake-trait-analysis/
├── README.md
├── requirements.txt
├── Snake_Trait_Analysis.ipynb
├── repttraits.csv
├── Data/
│   └── ReptTraits dataset v1-2.xlsx
└── figures/
    └── (generated analysis figures)
```


### Instructions

---

1. Clone the repository to your machine:
   `git clone https://github.com/bronwynrand/snake_trait_analysis.git`

2. Navigate to the project directory:
   `cd snake-trait-analysis`

3. Create a Python virtual environment:
   `python3 -m venv .venv`

4. Activate the environment:
   - Mac/Linux:
     `source .venv/bin/activate`
   - Windows (PowerShell):
     `.venv\Scripts\Activate.ps1`

5. Install the required Python libraries:
   `python -m pip install -r requirements.txt`

6. Start Jupyter Notebook:
   `jupyter notebook`

7. Open `Snake_Trait_Analysis.ipynb` and select the `.venv` Python environment as the notebook kernel.

The notebook can be run from beginning to end to reproduce the analysis and generate the figures.

### Notebook

---

`Snake_Trait_Analysis.ipynb`

This notebook contains: 
- Data preparation, exploratory data analysis and Random Forest classification.
- Comparisons of morphological, ecological and geographical characteristics between venomous and non-venomous snakes.
- Visualisations of the dataset and an evaluation of the Random Forest model.
- Annotations explaining the main stages of the analysis.

### Dataset

---

This project uses the publicly available ReptTraits dataset (version 1.2) [1].

- The original dataset contains information on 12,060 reptile species.
- The dataset was filtered to include only snakes (Serpentes), leaving 4,073 species.
- Species without a recorded venomous status were excluded, leaving 2,188 snake species for analysis.

The Excel dataset should be placed in the `Data` directory:

`./Data/ReptTraits dataset v1-2.xlsx`

### Outputs

---

Figures generated during the analysis are saved in the `figures` directory. These include:

- Missing data visualisation.
- Exploratory data analysis figures.
- Random Forest confusion matrix.
- Random Forest feature importance plot.

### Potential Issues

---

- The notebook requires the ReptTraits Excel dataset to be present in the `Data` directory. If the file is missing or located elsewhere, the dataset loading cell will return a file-not-found error.
- The notebook should be run from the project directory and from top to bottom to ensure that all variables and data processing steps are defined before they are used.
- If a required Python library is missing, install the dependencies using
  `python -m pip install -r requirements.txt`.

### References

---

[1] ReptTraits dataset, version 1.2. 
Oleksandra Oskyrko, Mi, C., Shai Meiri, & Du, W. (2024). ReptTraits: A comprehensive dataset of ecological traits in reptiles. Scientific Data, 11(1). https://doi.org/10.1038/s41597-024-03079-5


