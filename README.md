# SAS to R Comparison (610 Final Project)

This repository contains an R Markdown guide created by myself and Caden Sauve for a 610 final project. It demonstrates how to perform common data processing, summary statistics, and plotting tasks in R using a `cars.csv` dataset (a SAS comparison project).

## Note

- Don't forget to download the `cars.csv` data and keep it in the same directory as the `.Rmd` file, or change the file path in the markdown code before you run the code.

## Contents

* **Data Import:** Loading `.csv` files using `readr` and reviewing options for other file formats (SAS, SPSS, Stata, Excel).
* **Data Inspection & Cleaning:** Checking data types, handling missing values (`NA`), checking for duplicates, and converting currency text strings into numeric values using `dplyr` and `parse_number()`.
* **Data Manipulation:** Sorting, renaming columns, creating new variables, and recoding categories with `if_else()` and `case_when()`.
* **Summary Statistics:** Replicating SAS `PROC UNIVARIATE` and `PROC MEANS` outputs using `psych::describe()`, `summarise()`, `group_by()`, and `flextable`.
* **Data Visualization:** Replicating SAS `PROC SGPLOT` using `ggplot2` to build histograms, boxplots, scatterplots, and Q-Q plots.
* **Exporting Results:** Saving cleaned datasets and plots to `.csv`, `.xlsx`, `.rds`, and `.png` formats.

