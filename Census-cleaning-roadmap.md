# Section 2.2 · U.S. Census cleaning roadmap

Keep the original CSV intact. For each change, record the reason and check the result.

- [ ] **Investigate duplicates.** Are the three repeated rows blank separators or repeated observations?
- [ ] **Preserve the notes.** Keep the flag definitions and fact notes available for reference. The default CSV import can read the literal flag `NA` as missing.
- [ ] **Separate the footer.** Check the boundary at `FIPS Code`. Retain the identifier separately from the indicators and keep its leading zeros.
- [ ] **Investigate embedded flags.** Locate `D`, `FN` and `Z`. Decide how each affects the selected indicators before converting values.
- [ ] **Transpose the data.** Aim for one row per state and one column per characteristic. Keep the link between each fact and its notes.
- [ ] **Convert relevant features.** Check units, percent signs, currency symbols and thousands separators. Record how percentages are represented.
- [ ] **Validate the result.** Check for 50 distinct states, duplicate labels, unexpected missing values and conversion errors. Compare sample values with the CSV and revisit `nunique()` and `describe()`.
