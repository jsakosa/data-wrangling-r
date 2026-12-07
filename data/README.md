# Course Data: Data Wrangling with R (ITAO 30250)

Data files used in the lectures. Download a file, save it in a folder called `Data` next to your `.Rmd` file, and read it with a path such as `"./Data/billionaires.csv"`.

Most are class copies. They have been edited for teaching, so some of their problems are there on purpose. Use the original sources for any analysis outside this course.

Datasets that come with R packages (such as `billboard` and `who2` from `tidyr`) are not included: load them in R with the package.

## Files

| File | Used in | Description |
|:-----|:--------|:------------|
| `billionaires.csv` | Lessons 4–8, 12 | Billionaires from the Forbes World's Billionaires lists (1996, 2001, 2014): company, age, gender, country, and source of wealth. 2,614 rows, 22 columns. |
| `baseball_salaries.xlsx` | Lesson 4 | MLB player salaries (name, team, position, salary), one sheet per season, 2012–2018. |
| `crime.csv` | Lessons 4, 6–7 | Offenses known to law enforcement by state and city, 2019. 8,105 cities, 13 columns; FBI notes sit above the column names. |
| `accidents.csv` | Lessons 8–9 | Two-vehicle car accidents: each driver's date of birth, injury status (0 = not injured to 3 = died), and number of passengers. 500 rows, 7 columns. |

## Sources

- **billionaires.csv**: Freund, C., & Oliver, S. (2016). *The Origins of the Superrich: The Billionaire Characteristics Database* (Working Paper 16-1). Peterson Institute for International Economics. https://www.piie.com/publications/working-papers/origins-superrich-billionaire-characteristics-database. CSV version from the CORGIS Dataset Project: https://corgis-edu.github.io/corgis/csv/billionaires/. Adapted for class.
- **baseball_salaries.xlsx**: USA Today, MLB player salaries by season (for example, https://www.usatoday.com/sports/mlb/salaries/2018/player/all/). All pitchers are listed as "Pitcher." Adapted for class.
- **crime.csv**: U.S. Department of Justice, Federal Bureau of Investigation. (2020). *Crime in the United States, 2019*, Table 8: Offenses Known to Law Enforcement by State by City. Uniform Crime Reporting (UCR) Program. https://ucr.fbi.gov/crime-in-the-u.s/2019/crime-in-the-u.s.-2019/tables/table-8. Adapted for class.
- **accidents.csv**: Simulated data generated in R for this course. The records are not real accidents.
