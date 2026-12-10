# Elevate Labs - Task 1: Data Cleaning and Preprocessing

## Dataset
- **Source:** Netflix Movies and TV Shows (`netflix_titles.csv`)
- **Initial Shape:** 8,807 rows × 12 columns
- **Final Shape:** 8,797 rows × 13 columns

## Summary of Cleaning Steps
1. **Standardized Column Headers:** Converted all column names to lowercase and stripped whitespace.
2. **Corrected Misaligned Records:** Fixed 3 records (`s5542`, `s5795`, `s5814`) where movie durations (`74 min`, `84 min`, `66 min`) were shifted into the `rating` column.
3. **Handled Missing Values:**
   - Imputed nulls in `director` (2,634), `country` (831), `cast` (825), and `duration` (3) with `"Unknown"`.
   - Imputed 4 missing values in `rating` with `"Not Rated"`.
   - Dropped 10 rows with missing `date_added` values to preserve date integrity.
4. **Removed Duplicates:** Checked and verified 0 exact duplicate rows across the dataset.
5. **Standardized Text & Categories:** Stripped leading/trailing whitespace across all text columns and unified `NR` and `UR` ratings into `"Not Rated"`.
6. **Formatted Dates & Data Types:** Converted `date_added` into proper `datetime` objects, added a standardized `dd-mm-yyyy` column (`date_added_formatted`), and ensured `release_year` is stored as integer (`int`).
