# Spain wage structure analysis (INE, 1995-2022)

Coursework notebook (Práctica 2): analysis of the Spanish Wage Structure Survey (*Encuesta de Estructura Salarial*, INE) from 1995 to 2022, combined with population census data.

[`Entrega2.ipynb`](Entrega2.ipynb) covers:

- Loading the census and the survey microdata of seven editions
- Pre-processing and harmonising variables across years
- Analysis: male and female respondents, part-time jobs, population change
- Visualisation, including maps by autonomous region
- Further analysis of salary by sex, working-time type, seniority and other variables

Libraries: pandas, NumPy, matplotlib, seaborn, geopandas.

## Data

`data/` holds the smaller auxiliary files (region boundaries, population file, HDF5 store and the combined survey export). The notebook expects all files in its own folder.

The raw survey microdata (`EES_cuatrienal_1995.csv`, `EES_cuatrienal_2002.csv`, `EES_cuatrienal_2006.csv`, `EES_2010.csv`, `EES_2014.csv`, `EES_2018.csv`, `EES_2022.tab`, about 300 MB) and `ResultadosINE2025.html` are not included; they are public and can be downloaded from the [INE](https://www.ine.es) website.
