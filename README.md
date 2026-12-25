# U.S. firearm background checks and state demographics, 2016

Udacity Data Analyst Nanodegree · Data Analysis with pandas and NumPy

[Open the notebook](starter/Investigate_a_Dataset.ipynb)

How did handgun and long gun background check rates vary with state demographics? This analysis combines FBI NICS and U.S. Census data for all 50 states and measures checks per 100,000 residents.

Of 16 Census features, three remained statistically significant after Holm adjustment. Check rates were lower in states with larger Asian alone population shares and higher in states with larger White alone (non-Hispanic) or American Indian and Alaska Native alone shares. These correlations describe states and cannot establish causation or individual behavior.

## Run locally

Place `gun_data.csv` and `US_Census_Data.csv` from the Udacity project workspace in `starter/Data/`. From the repository root in PowerShell, run

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Open the notebook in `starter/` and run all cells using the `.venv` kernel. The notebook loads the bundled [Inter](fonts/OFL.txt) fonts.
