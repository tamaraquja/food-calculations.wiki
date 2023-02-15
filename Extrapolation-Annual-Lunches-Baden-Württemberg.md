# Baden-Württemberg
Extrapolation of the number of out-of-home lunches consumed annually in the German federal state of Baden-Württemberg.

## Baseline
| Variable | Value | Source |
| --- | --- | --- |
| Population Baden-Württemberg as of 31. December 2021: <br>  | **11,1 Mio.** | [Statistisches Landesamt, 2022](https://www.statistik-bw.de/BevoelkGebiet/Bevoelkerung/99025010.tab?R=LA) |
| Approximation of annual working days: | **205** | [Institut für Arbeitsmarkt- und Berufsforschung, 2021](https://doku.iab.de/arbeitsmarktdaten/AZ_Komponenten.xlsx)
| Extrapolation  of annual working weeks: <br> - 365 days minus the weekends <br> - of which 205 are actually being worked on on average, resulting in a ratio of <br> - applied to the total amount of yearly weeks | <br> 365 - (52 x 2) = 261 _(ca. 260)_ <br> 205 / 260 = 0,79 <br> 52 x 0,79 = **ca. 40** | _own calculation_ |

## Regularity of meals consumed in canteens
_Based on a survey representing Germany as of 2019, [forsa, 2020](https://www.bmel.de/SharedDocs/Downloads/DE/_Ernaehrung/forsa-ernaehrungsreport-2020-tabellen.pdf;jsessionid=49BACA9880EB7DFC1E8D4CF995C3A415.internet2841?__blob=publicationFile&v=3)_
| Reqgularity <br> _acc. to survey_ | Regularity as total number <br> _(meals for one person per year)_ | Total number calculation  | Percentage <br> _acc. to survey_ | 
| --- | --- | --- | --- |
| Daily | 205 | _**205** average working days_ | 3% |
| Multiple times per week | 90 | _average of 2, 3, 4 times per week as the only possible values_; <br> _(since 1 = once per week, and >5 = daily)_; <br> $$\frac{1}{(n-i+1)} \sum_{i=2}^{n=4} i = 3$$ <br> _3 days x 40 working weeks = **120**_ | 10% |
| Once per week | 30 | _**40** average working weeks_ | 3% |
| Multiple times per month | 30 | _average of 2, 3 times per month as the only possible values_; <br> _(since 1 = once per month, and >4 = once per week)_; <br> $$\frac{1}{(n-i+1)} \sum_{i=2}^{n=3} i = 2,5$$ _<br> 2.5 days x 12 months = **30**_ | 4% |
| Once per month | 12 | _**12** months per year_ | 4% |
| Less | 6 | _average of never (0) and once a month (12) <br> average (0 - 12) = **6**_ | 12% |
| Never | 0 | _-_| 64% |

## Calculation of meals consumed in canteens in Baden-Württemberg
| Calculation | Meals in Million |
| --- | --- |
| 11.1 Mio x 3% daily consumers x 205 relevant days | 68 |
| 11.1 Mio x 10% mtpw consumers x 90 relevant days | 133 |
| 11.1 Mio x 3% weekly consumers x 30 relevant days | 13 |
| 11.1 Mio x 4% mtpm consumers x 30 relevant days | 13 |
| 11.1 Mio x 4% monthly consumers x 12 relevant days | 5 |
| 11.1 Mio x 12% less freq. consumers x 6 relevant days | 8 |
| **Sum** | **241** |


### _Limitations_
- The survey was conducted with people aged 14 years and older, although we assume it to be representative of the entire population
- We further assume that the number of people (especially infants and newborns) equal out those who receive catering on a daily basis (elderly care, hospital)
 