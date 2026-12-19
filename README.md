# Investigating U.S. firearm background checks

Udacity Data Analyst Nanodegree · Data Analysis with pandas and NumPy

[Open the notebook](starter/Investigate_a_Dataset.ipynb)

This project pairs monthly FBI NICS background check counts with state-level U.S. Census data. A background check does not necessarily correspond to a firearm purchase.

## Run locally

Download the two CSV files from the Udacity project workspace and place them in `starter/Data/` as `gun_data.csv` and `US_Census_Data.csv`. The data and course documents stay local.

From the repository root in Windows PowerShell, run the following commands.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Alternatively, open the repository in VS Code and select the Python 3.12 kernel from `.venv`. Run the notebook from the top. The setup cell registers [Inter](fonts/OFL.txt) for plots without requiring a system font installation.

Before submitting the public GitHub link, save the notebook with its outputs and check that the tables and charts render on GitHub.
