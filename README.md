# Landslide Occurrences

This project aims to predict landslide occurrences using spatial and topographic data. The analysis combines machine learning models to evaluate and compare their predictive performance.

---

## Project Overview

- **Goal:** Predict landslide occurrences based on spatial and topographic features.  
- **R Markdown file included:**  
  The analysis combines and compares Random Forest, K-Nearest Neighbors (KNN), and Decision Tree models.  
- **Dataset:**  
  *The dataset used for this analysis is not included in the repository due to size/privacy restrictions.*  
- **Project type:**  
  This project was developed as part of a university course.

---

## R Packages Used

- `rsaga` – interface to SAGA GIS  
- `tidyverse` – data manipulation and visualization  
- `terra` – spatial data analysis  
- `sf` – handling vector spatial data  
- `tidymodels` – machine learning framework  
- `kknn` – K-Nearest Neighbors  
- `dt` – Decision Tree  
- `purrr` – functional programming  
- `viridis` – color scales  
- `timetk` – time series analysis  
- `ranger` – Random Forest  
- `xgboost` – gradient boosting  
- `workflowsets` – workflow management  
- `ggpubr` – publication-ready plots  
- `visdat` – visualization of missing data  
- `rpart.plot` – plotting decision trees  
- `kableExtra` – tables  
- `doparallel` – parallel processing  
- `vip` – variable importance plots

---

## How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/tatjanapesi/landslide-occurrences.git
   ```
2. Open the .Rmd file in RStudio.
3. Install the required R packages if not already installed:
   ```bash
   install.packages(c("rsaga", "tidyverse", "terra", "sf", "tidymodels", "kknn", 
                   "dt", "purrr", "viridis", "timetk", "ranger", "xgboost", 
                   "workflowsets", "ggpubr", "visdat", "rpart.plot", "kableExtra", 
                   "doparallel", "vip"))
   ```
4. Run the R Markdown document to perform data preprocessing, model training, and evaluation.

## Notes

Since this project was part of a university course, results are for educational purposes only. Dataset paths inside the R Markdown file may need to be updated according to your local setup.

