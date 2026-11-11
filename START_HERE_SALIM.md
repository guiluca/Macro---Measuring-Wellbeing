# Salim's contribution: GDP per capita versus human development

Your section is Part 4.2, Question 7. It answers: do countries with more output per person also rank higher on human development?

## What changed

The earlier version used GNI per capita because GDP per capita was missing from the download. This version adds actual GDP per capita, PPP (constant 2021 international dollars), from the World Bank. GDP measures production inside a country. GNI measures income accruing to residents, including net primary income from abroad. PPP adjusts for differences in prices across countries.

Both the GDP observations and the HDI observations now refer to 2023. There is no fallback to an older year or to GNI. The download was taken on 11 November 2026. Data revisions mean the World Bank vintage is newer than the UNDP report vintage.

The analysis matches 186 countries, rather than the previous 153. It calculates both ranks among the SAME 186 countries. Missing GDP data excludes Cuba, Eritrea, Liechtenstein, South Sudan, Syrian Arab Republic, Venezuela and Yemen. World Bank regional aggregates are excluded.

I replaced the Question 7 introduction, calculation, scatterplot, interpretation and examples table. I corrected its comparison of PPP and market exchange rates, updated the related policy paragraph, and clarified limitations in the policy wording. I retained the original analyses in the other questions. I ran all 37 code cells successfully with no errors.

The original completed notebook filename stays the same. The repository README now points to it rather than the starter tutorial. Your two slide previews are in `presentation/`. The editable slides are also available in this chat's presentation viewer.

## Results you should know

| Measure | Result |
|---|---:|
| Shared sample | 186 countries, 2023 |
| Correlation of the two rank columns | 0.964873, rounded to 0.965 |
| Average-rank Spearman check | 0.964752, also 0.965 when rounded |
| Morocco GDP per capita PPP | 8,915.35 constant 2021 international dollars |
| Morocco GDP rank in shared sample | 124 |
| Morocco HDI rank in shared sample | 118 |
| Morocco official global HDI rank | 120 of 193 |
| Morocco health / education / income indices | 0.851 / 0.625 / 0.674 |

Rank 1 means highest. A larger rank number means a lower position. The positive six-place gap means Morocco ranks six places better on HDI than on GDP per capita in this sample. That gap does not measure policy efficiency.

## How the method works

1. Read the saved World Bank GDP CSV for 2023.
2. Match country names to the UNDP table, retaining ISO codes and original source names. Check that each country appears once.
3. Keep countries with both GDP and HDI.
4. Rank both measures from highest to lowest within this shared sample. Tied observations share the minimum rank.
5. Plot HDI rank horizontally and GDP rank vertically, then calculate the correlation of the two rank columns.

In the notebook, Question 7's first code cell performs steps 1–4. The next cell draws the scatterplot. The subsequent cells build and validate the four-box table. You should be able to explain this sequence without memorising every Python command.

## Why the four-box table changed

The exercise asks for three countries in each box. With the new data, using the GDP median and an HDI threshold of 0.700 leaves the higher-GDP/lower-HDI box empty. Using HDI 0.800 leaves the lower-GDP/higher-HDI box empty.

The main table therefore uses the sample median of each measure. Higher GDP means above 16,355.01 international dollars. Higher HDI means above 0.765. These are relative labels, not World Bank income groups or UN categories. Both UN-threshold checks remain in the notebook, including their empty cells.

| | Lower HDI | Higher HDI |
|---|---|---|
| Lower GDP | Somalia, Central African Republic, Chad | Tonga, Sri Lanka, Peru |
| Higher GDP | Saint Lucia, Suriname, Botswana | Iceland, Norway, Switzerland |

There are 86 countries in each matching box and seven in each mixed box. The notebook asserts that all twelve selected examples belong to their stated boxes.

## Speaking script: about three minutes

### Slide 1

We wanted to test whether countries that produce more per person also achieve higher human development.

First, we downloaded GDP per capita from the World Bank for 2023. We used purchasing power parity, or PPP, which adjusts for differences in prices between countries. Second, we matched countries to the UNDP HDI data for the same year. Third, we ranked both measures among exactly the same 186 countries, with rank one meaning highest.

The correlation of these rank columns is 0.965, so there is strong agreement overall. Countries with higher output per person usually also have higher human development.

But the measures still give different information. Tonga ranks 91st on HDI and 132nd on GDP per capita. Guyana shows the opposite pattern: 88th on HDI and 32nd on GDP per capita.

Some correlation is built in because income is one of the HDI's components. This chart alone cannot prove that income causes better health or schooling.

### Slide 2

For Morocco, GDP per person is about 8,915 constant 2021 international dollars. It ranks 124th on GDP per capita and 118th on HDI in our common sample. The six-place gap is small compared with the largest gaps elsewhere.

Morocco's official global HDI rank remains 120 out of 193. Here, seven countries lack GDP data, so we recalculate its HDI rank among 186. This is a change in the comparison sample, not progress over time.

To understand policy priorities, we look inside the HDI. Education is 0.625, below health at 0.851 and income at 0.674. Adults aged 25 and above have about 6.2 years of schooling on average.

This supports investigating adult education alongside the child-nutrition issue identified earlier. We still need evidence about actual programmes and their costs before choosing a budget change.

Our main lesson is to read GDP, the HDI and specific indicators together.

## Questions you may get

**Why use PPP?** A dollar converted at market exchange rates buys different quantities in different countries. PPP improves comparisons of purchasing power.

**Why does the HDI use GNI while your chart uses GDP?** The HDI's income component measures residents' income. Question 7 asks us to compare the HDI with domestic output per person. They are intentionally different measures.

**What does 0.965 mean?** The rankings move together very strongly. It does not mean GDP explains 96.5% of wellbeing, and it is not a causal estimate.

**Why is Morocco 118th here and 120th elsewhere?** This question includes 186 countries. The official table includes 193. Ranks depend on who is in the comparison.

**Did Morocco improve from 120th to 62nd?** No. In Question 5, the official and alternative indices use the same 140-country sample: 83rd versus 62nd. That is a change of indicator design, not an improvement over time.

**Why not use the UN categories in the main four-box table?** They leave one box empty with the sample GDP median. The notebook shows those results honestly and uses sample medians for the table requiring three examples per box.

**Does the chart prove what caused a country's ranking?** No. Explaining historical causes requires additional evidence. We removed unsupported causal explanations from Question 7.

**What limitations matter for the broader project?** Morocco's literacy value is missing in the original download, so its alternative education score averages two indicators. Its stunting observation is from 2019, while its alternative university, teacher and mortality observations are from 2024. The approximately 30% investment share covers public and private gross capital formation, not an available public budget. These details matter when explaining the policy recommendation.

## Using the files

Open the completed notebook in the `notebooks` folder. Keep the supplied `data` folder in the same project folder as `notebooks`. Run the cells in order. No World Bank internet connection is needed to reproduce the saved calculations.

The two PNG slides can go into Canva as images. Use the editable presentation in this chat for changing the chart or text. The chat does not assign speaking roles formally, so tell the group that you completed Question 7 and would like to present this comparison. The group still needs to assemble the full 15-minute deck, agree on speaking order, rehearse, and confirm BBUltra submission instructions.

## Sources

- World Bank indicator: https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.KD
- Raw GDP API: https://api.worldbank.org/v2/country/all/indicator/NY.GDP.PCAP.PP.KD?date=2023&format=json&per_page=400
- Country metadata API: https://api.worldbank.org/v2/country?format=json&per_page=400
- UNDP HDR 2025, Table 1: supplied `HDR25_Statistical_Annex_HDI_Table.xlsx`, observations for 2023.
- CORE assignment: https://books.core-econ.org/doing-economics/book/text/04-06.html
- Reproduction and exclusions: `data/GDP_SOURCE.md`.
