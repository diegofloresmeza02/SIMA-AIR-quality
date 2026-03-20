# 📊 Air Quality Analysis – SIMA Dataset

**Multivariate Methods · Etapa 3: Adecuación y/o validación del modelo**

| Integrante | Matrícula |
|---|---|
| Diego Alejandro Flores Meza | A00831191 |
| Rodrigo López Gómez | A01275067 |
| Mariano Luna Tress | A01734509 |
| Patrick Galán Cárdenas | A01730687 |
| Arnulfo Andrés Treviño Galán | A00828184 |
| Deborah Tirado Hernández | A01746806 |

---

## What does this project do?

Analysis and validation of a predictive model using air quality and meteorological data from the **SIMA** (Sistema Integral de Monitoreo Ambiental) monitoring network. The notebook covers:

1. **Data understanding** – Exploration of meteorological and contaminant datasets.
2. **Data cleaning** – Handling missing values using hourly medians.
3. **Feature engineering** – Encoding, scaling, and discretization.
4. **Model training & evaluation** – Cross-validation with stratified K-Fold, confusion matrix, accuracy, recall, precision, and F1 score.

---

## Requirements

- Python 3.7+
- Google Colab (recommended) or Jupyter Notebook

### Libraries used

```bash
pip install pandas numpy matplotlib seaborn missingno scikit-learn
```

---

## How to run it

1. Open `Reto.ipynb` in **Google Colab**.
2. Mount your Google Drive and update the file paths in the data loading cells to point to your own copies of:
   - `BD_Tec_Banderas_meteo.xlsx - TOUT.csv`
   - `BD_Tec_banderas_contaminantes.xlsx - SO2.csv`
   - `Datos.csv`
3. Run all cells in order.

---

## Notes

The dataset contains hourly air quality readings across multiple monitoring stations from 2017 to 2021. Missing values are imputed using the median of each hour of the day to preserve daily patterns.
