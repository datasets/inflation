Prices rose by more than 8% in half the world's countries in 2022; by 2025 the typical country was back to 3%. The worst year was 1974, at 17% by the GDP deflator. Annual inflation rates by country and World Bank aggregate, using consumer prices and the GDP deflator. Both measures are annual percentage changes, not price-index levels.

## Data

- `data/inflation-consumer.csv`: [consumer-price inflation (FP.CPI.TOTL.ZG)](https://data.worldbank.org/indicator/FP.CPI.TOTL.ZG), with observations from 1960.
- `data/inflation-gdp.csv`: [GDP-deflator inflation (NY.GDP.DEFL.KD.ZG)](https://data.worldbank.org/indicator/NY.GDP.DEFL.KD.ZG), with observations from 1961.

Each file contains `Country`, `Country Code`, `Year` and `Inflation`. Countries, territories and World Bank aggregates appear together; filter the country code to select the series you need. Coverage varies by economy. Missing country-year observations are omitted, not zero and not estimates to fill without a stated method. The charts show the World Bank's published World aggregate (`WLD`), which is the median country's rate, not an average weighted by the size of economies. A weighted average is usually higher (not in 2005 to 2009): the IMF puts world inflation at 8.7% in 2022 and 4.1% in 2025 ([core/imf-world-economic-outlook](https://datahub.io/core/imf-world-economic-outlook)). The World series starts in 1981 for consumer prices and 1962 for the GDP deflator.

## Source and licence

Source: World Bank, World Development Indicators. The consumer-price series credits the IMF's International Financial Statistics; the GDP-deflator series draws on national accounts and World Bank estimates. Both indicator pages label the data [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); credit the World Bank and the indicator. The maintainers' own packaging is dedicated under [PDDL](https://opendatacommons.org/licenses/pddl/1-0/), without removing the source attribution requirement.

## Preparation and upkeep

Updated quarterly by `.github/workflows/actions.yml`. The refresh validates the package and runs the shared DataPressr data gate before committing.

With Python 3 installed, download and process both indicators with:

```bash
make data
```
