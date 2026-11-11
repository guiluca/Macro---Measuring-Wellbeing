# Question 7 data source

World Bank, World Development Indicators. Series NY.GDP.PCAP.PP.KD: GDP per capita, PPP (constant 2021 international $).
Observation year: 2023 only. Downloaded: 11 November 2026. API lastupdated: 2026-11-11.
Indicator: https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.KD
API: https://api.worldbank.org/v2/country/all/indicator/NY.GDP.PCAP.PP.KD?date=2023&format=json&per_page=400
Country metadata: https://api.worldbank.org/v2/country?format=json&per_page=400

Excluded aggregate records using the World Bank country metadata region.id == NA rule. Retained 197 economies with nonmissing 2023 observations; matched 186 to the supplied UNDP 2025 Table 1, whose observation year is 2023. Retained ISO codes and original names. Applied the existing notebook's explicit World Bank-to-UNDP country-name map. The raw API JSON files are included. Missing UNDP countries: Cuba, Eritrea, Liechtenstein, South Sudan, Syrian Arab Republic, Venezuela (Bolivarian Republic of), Yemen.

No older-year substitution, interpolation or GNI fallback. Download revisions can differ from the vintage of the UNDP report. The rank correlation is Pearson correlation of competition-rank columns (ties method=min); average-rank Spearman is also printed in the notebook. GDP per capita is output, while the HDI income component uses GNI.

GDP source snapshot SHA256: 66e3113f89926d5e0a3f4e09d894eea6a34b9b226251172333fdd7f2bc867677
