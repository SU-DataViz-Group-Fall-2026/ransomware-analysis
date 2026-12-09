# Ransomware, Cyber Incidents and the Countries They Hit

**A visual analysis of leak-site ransomware victims and politically significant cyber incidents, 2000 to 2026**

DATA 5310 Final Group Project

Authors: Maya Silver, Gurpreet Kaur, Badamgarav Battushig, Jack Lichwa

Date: 12/09/2026

## Contents

- [1. Background](#1-background)
- [2. Data Sources](#2-data-sources)
- [3. Data Preparation](#3-data-preparation)
- [4. Visualizations and Justifications](#4-visualizations-and-justifications)
  - [4.1 Shared Design Choices](#41-shared-design-choices)
  - [4.2 Growth of Ransomware](#42-growth-of-ransomware)
  - [4.3 Who is Behind Political Cyberattacks?](#43-who-is-behind-political-cyberattacks)
  - [4.4 Severity, Sectors and Geography](#44-severity-sectors-and-geography)
  - [4.5 Patterns in Reported Attacks](#45-patterns-in-reported-attacks)
- [5. Findings](#5-findings)
- [6. Conclusion](#6-conclusion)
- [7. References](#7-references)

## 1. Background

Cyber attacks now affect governments, hospitals, schools, banks and small businesses in nearly every country. Two kinds of attack dominate public attention. The first is ransomware, in which criminal groups encrypt or steal an organization's data and demand payment. Many of these groups run leak sites where they publicly name victims who refuse to pay, which creates a large public record of criminal activity. The second is politically significant cyber operations, such as espionage or disruption carried out by state-backed groups against governments and critical infrastructure.

These two kinds of attack are usually studied separately. Ransomware is tracked by security researchers through leak-site monitoring, while state-linked operations are tracked by policy researchers through news reports and official attributions. Comparing them helps show how much of the ransomware problem reaches the political record, and which countries carry the greatest burden once differences in population and wealth are taken into account.

This report uses visualization to explore four connected questions:

1.  **Growth.** How fast is the number of ransomware victims named on leak sites growing, and is the growth driven by more groups or by busier groups?

2.  **Agreement between sources.** Do criminal leak-site data and a research database of politically significant incidents tell the same story over time and across countries?

3.  **Geography.** Which countries are hit hardest, and does the picture change when counts are adjusted for population and national wealth?

4.  **Actors and impact.** Which attacker countries target which sectors, how severe are ransomware incidents compared with other incidents, and how much of the record is ever attributed to an attacker?

Together, these questions aim to separate the real growth of ransomware from changes in how it is monitored, and to show where the data supports firm conclusions and where it does not.

## 2. Data Sources

The analysis combines four public datasets. EuRepoC is the core dataset; the other three add the volume of criminal ransomware activity, news-based detail on individual incidents, and country context. All files and code are stored in the group's GitHub repository ([https://github.com/SU-DataViz-Group-Fall-2026/ransomware-analysis](https://github.com/SU-DataViz-Group-Fall-2026/ransomware-analysis)).

**EuRepoC Global Dataset of Cyber Incidents**, version 1.3 (European Repository of Cyber Incidents, Zenodo, 2025; [https://zenodo.org/records/14965395](https://zenodo.org/records/14965395)). One row is one politically significant cyber incident, with 3,414 incidents in the raw file. After cleaning, 3,073 incidents remain: those with a valid start date between 2000 and 2024 that target at least one country.

Key variables:

-   start_date: when the incident began

-   incident_type: data theft, disruption, hijacking, or ransomware

-   receiver_country and receiver_category: the target country and sector

-   initiator_country and initiator_category: the attacker's country and type (state, state-affiliated, non-state)

-   weighted_intensity and impact_indicator_label: severity and impact scores

-   number_political_responses: political responses to the incident

-   mitre_initial_access: how the attacker gained access, using the MITRE ATT&CK framework

**Ransomware.live** (Mousqueton, accessed 16 November 2026; [https://www.ransomware.live](https://www.ransomware.live)). One row is one victim claim posted on a ransomware leak site, with 33,697 claims by 347 groups from January 2021 to November 2026. Key variables:

-   victim: the named organization (redacted in our analysis)

-   group: the ransomware group that posted the claim

-   attack_date: the date of the attack or post

-   country_code: the victim's country

-   sector: the victim's industry

**The Ransomware Decade** (Zenodo; [https://zenodo.org/records/15571866](https://zenodo.org/records/15571866)). One row is one ransomware incident reported in the news, with 4,070 incidents and 143 columns. Key variables:

-   incident-date: when the incident occurred

-   attacker: the group named in news coverage

-   data_exfiltration and operational_impact: whether data was stolen or operations were disrupted

-   ransom_demanded and payment_outcome: whether a ransom was demanded, and whether it was paid, refused, or unknown

**World Bank World Development Indicators** (World Bank, accessed 16 November 2026; [https://data.worldbank.org](https://data.worldbank.org)). One row is one country in one year, covering about 215 countries from 2000 to 2024. Key variables:

-   population: total population (SP.POP.TOTL)

-   gdp_per_capita: GDP per capita in current US dollars (NY.GDP.PCAP.CD)

-   internet_users_pct: share of the population using the internet (IT.NET.USER.ZS)

-   region and income_level: from the World Bank country metadata

## 3. Data Preparation

-   **Cleaning.** Victim names in Ransomware.live and the Ransomware Decade were redacted for privacy before analysis. Dates were converted to a single date format, and rows with invalid dates were dropped. Country names and codes were standardized to two-letter ISO codes. The World Bank files were filtered to real countries by removing the 48 aggregate rows (such as "World" or "High income"), and 2025 was dropped because it was mostly empty.

-   **Transformation.** EuRepoC incidents that hit several countries were split into one row per target country (4,437 rows for 3,073 incidents), and fields with several values, such as sector, were split the same way. The World Bank files were reshaped from one column per year into a single year column. Gaps between two known years were filled by linear interpolation and flagged.

-   **Merging. E**uRepoC was joined to the World Bank data by target country and year, and 98.4% of rows matched (eurepoc_ransomware.csv, 4,437 rows). Each Ransomware.live claim was linked to the Ransomware Decade incident with the same cleaned victim name and a date at most 90 days apart, and a full outer join on that link kept every claim and every unmatched Decade incident (ransomware_live_decade.csv, 36,778 rows). 1,049 leak-site claims and 212 EuRepoC incidents are linked across sources.

-   **Normalization.** Country counts were divided by World Bank population to give victims per million people, because large countries naturally have more victims. Shares replace counts when groups differ in size, such as ransomware and other incidents in Figure 7. Figure 2 indexes each measure to its early-2022 level (= 100), and log scales are used where values span several orders of magnitude (Figure 10).

-   **Missing values and filtering.** Ransomware.live's country column is mostly empty before 2024, so country-level charts use 2025 victims, divided by 2024 World Bank population because World Bank data stops at 2024. We tested recovering missing countries from victims' website domains, but it filled only about 1.5% of the gap, because most domains end in .com. Incidents with no attacker type were kept as "Unknown" instead of being dropped (Figure 6), and victims with no known sector were left out of the sector chart (Figure 8). Countries under one million people were removed from Figure 10 because their rates swing widely.

## 4. Visualizations and Justifications

### 4.1 Shared Design Choices

The following design choices apply across all figures and are described once here.

-   **Color.** Each dataset has a fixed color: red for Ransomware.live, navy for EuRepoC, and blue for the Ransomware Decade, with gray for missing or secondary data. Ordered variables, such as cohort year and binned map classes, use light-to-dark sequential palettes. Hue changes are reserved for unordered categories.

-   **Position for the main comparison.** Following the effectiveness ranking of visual channels, the key quantity in each chart is encoded by position on a common scale. Color and size carry secondary information such as dataset, region, or population.

-   **Scales and measures.** Count axes start at zero, log scales are used where values span several orders of magnitude, and a square-root color scale keeps extreme values from washing out the rest. Shares replace counts when group sizes or coverage differ, with counts printed where a share rests on few incidents.

-   **Labels and titles.** Lines and points are labeled directly instead of through legends. Titles state the takeaway, and subtitles describe the data and encodings.

### 4.2 Growth of Ransomware

*Figure 1: Ransomware victims posted on leak sites per month, January 2022 to October 2026 (Ransomware.live). The thick line is the 12-month average; dashed lines give each year's average.*

![Figure 1](img/visualization.png)

*Figure 1* measures how fast leak-site victims are growing. Gangs now name about three times as many victims per month as in 2022: an average of 264 a month in 2022 and 855 in 2026. Spikes can come from a single group, such as Cl0p posting 335 of the 1,049 victims in February 2025.

A line over a light area is the standard form for a monthly time series, and the y-axis starts at zero so the growth is not exaggerated. The 12-month average cuts through month-to-month noise, and the yearly averages are written on the chart so "three times" can be read exactly. Monthly bars were tested first, but 58 bars buried the trend.

*Figure 2: Victims, active groups and victims per active group, each indexed to its January to June 2022 average (= 100), three-month moving average*

![Figure 2](img/visualization2.png)

Monthly victims equal active groups multiplied by victims per group, so *Figure 2* asks which of the two drove the growth. By October 2026 victims were at 4.0 times their early-2022 level and active groups at 3.6 times, while victims per group stayed at 1.1 times. About 93% of the growth comes from more groups, not busier ones.

Indexing puts three measures with different units on one scale, where 100 means the early-2022 level. A dual-axis chart was rejected because the choice of two scales decides how similar the lines look. Victims are orange and groups navy, while the flat victims-per-group line is gray so it fades into the background.

*Figure 3: Monthly victims for the 15 biggest ransomware groups, sorted by first appearance, with major takedowns and shutdowns marked.*

![Figure 3](img/visualization3.png)

*Figure 3* shows how long the biggest groups stay active and who replaces them. LockBit fades after the police operation against it in February 2024, ALPHV (BlackCat) disappears after its exit scam in March 2024, and RansomHub goes offline in April 2025. Qilin and The Gentlemen now post the most victims. The 10 biggest groups account for only 45% of all victims, so no single takedown has reduced the total for long.

A heat map gives each group its own row, so periods of activity read at a glance, and sorting rows by first appearance shows new groups arriving over time. Fifteen overlapping lines were unreadable. A linear color scale let Clop's few extreme months wash out every other cell, so a square-root scale with sequential blues was used. The key events are dashed lines with short labels.

### 4.3 Who is Behind Political Cyberattacks?

*Figure 4: Share of EuRepoC incidents that hit at least one highly connected country (over 80% of people online), 2011 to 2024.*

![Figure 4](img/visualization4.png)

Figure 4 tests whether being online makes a country a bigger target. In 2011 only 22% of incidents hit a highly connected country; by 2024, 93% did. The largest jumps line up with hacking around the 2016 US election and with Russia's invasion of Ukraine in 2022.

One line answers one question, and the y-axis runs from 0% to 100% so the rise is not exaggerated. The first and last values are labeled and two short notes explain the jumps. One line per internet-use group was tested first, but the crossing lines hid the message, and stacked bars were rejected because the segments do not share a baseline. Years before 2011 have too few incidents for a stable percentage.

*Figure 5: Share of EuRepoC incidents by World Bank income group of the attacking country (left, orange) and the attacked country (right, navy).*

![Figure 5](img/visualization5.png)

*Figure 5* compares the wealth of the countries behind political cyber attacks with the wealth of the countries they hit. Attacks flow mostly from middle-income countries toward rich ones. Upper-middle-income countries such as China, Iran, and Ukraine account for 45% of attributed attackers, and middle-income countries overall for 56%. On the target side, two-thirds of incidents (67%) hit high-income countries such as the United States and Germany, while low-income countries are rarely targeted (3%).

A back-to-back bar chart puts attackers and targets on either side of a shared axis, with income groups in the same order, so each group can be compared directly across the two sides. Shares are used instead of counts so both sides sum to 100%, and the three most common countries in each bar are printed beside it to make the groups concrete. Orange separates attackers from targets in navy. This is an exception to the report's dataset color scheme, because both sides come from EuRepoC.

It should be noted that the attacker side includes only incidents with an attributed country.

*Figure 6: Share of EuRepoC incidents by attacker type and start year, 2010 to 2024.*

![Figure 6](img/visualization6.png)

This figure shows how much of the cyber incident record is attributed, and to which kind of actor. From 2010 to 2016, most incidents were attributed, largely to non-state actors. State and state-affiliated attackers grew to about two-thirds of incidents in 2019 and 2020. After 2021, the unattributed share rose sharply, to almost 60% in 2024. A check of the 41 state-backed incidents in 2020 found only one linked to an election, so the earlier peak reflects broader state activity rather than a single event.

A 100% stacked area shows each attacker type's share of each year, so years with very different totals can be compared; raw counts were tested first, but the jump in incidents after 2022 hid the mix. State-backed types use two navy shades to group them visually, non-state uses a contrasting amber, and unknown is light gray so it reads as missing.

One consideration is attribution often comes years after an incident, so recent years will likely become more attributed over time. Yearly counts are small, so single-year swings should be read with caution.

### 4.4 Severity, Sectors and Geography

*Figure 7: Distribution of weighted cyber intensity for ransomware incidents (n = 476) and all other EuRepoC incidents (n = 2,597), 2000 to 2024.*

![Figure 7](img/visualization7.png)

This figure tests whether ransomware incidents are more severe than other cyber incidents. They are: the median ransomware incident scores 4 on EuRepoC's intensity scale, compared with 2 for other incidents. Nearly all ransomware incidents score between 3 and 6, while other incidents cluster at 1.

Two aligned histograms on identical scales let the distributions be compared by position, with shares instead of counts because the groups differ greatly in size where a dashed line marks each median. A boxplot was tested first but hid the shape, since the scores are whole numbers.

Note, the intensity score adds up data theft, disruption, and hijacking, and ransomware usually involves several of these, so part of the gap comes from how the score is built.

*Figure 8: Top 10 sectors among Ransomware.live victims with a known sector, 2025.*

![Figure 8](img/visualization8.png)

*Figure 8* shows which sectors gangs post the most victims from. Manufacturing leads with 1,526 victims (20%), followed by technology (1,214, 16%) and professional services (1,205, 16%), so these three make up about half of all 2025 victims with a known sector. Healthcare is fifth with 648 (8%).

Ranked horizontal bars on a shared baseline make the order easy to read and leave room for long sector names. Counts and shares are printed at the end of each bar, so the x-axis is hidden to raise the data-ink ratio, and one color is used because the chart shows a single measure. Sector coverage differs between years, so only the latest complete year is shown.

*Figure 9: Ransomware leak-site victims in 2025 by country, raw counts (left) and victims per million people (right).*

![Figure 9](img/visualization9.png)

*Figure 9* asks whether the geography of ransomware changes once country size is taken into account. In raw counts the United States (3,809 victims) stands alone, and large countries such as India and Brazil stand out. Per million people, small wealthy countries such as Singapore (11.1) and Canada (9.3) rise to the top, while India (0.1 per million) drops to the lowest class.

Two maps side by side with the same blue palette and binned classes let the reader compare them directly, and binned colors are easier to read off a map than a gradient. The Equal Earth projection distorts country sizes less than Mercator. A single raw-count map on a continuous scale was almost one color because the United States swamped every other country.

*Figure 10: Leak-site victims per million people in 2025 against GDP per capita in 2024, both on log scales.*

![Figure 10](img/visualization10.png)

*Figure 10* tests whether richer countries are named on leak sites more often per person. They are: victims per million people rise closely with GDP per capita (log-log correlation = 0.89). The median high-income country has 2.3 victims per million, compared with 0.04 for low-income countries, a gap of about 60 times. China and Russia sit far below the trend line. China has about 0.03 victims per million despite a GDP per capita of around \$13,000. The data cannot explain this, but it is consistent with gangs avoiding some countries or with less reporting from them.

Log scales on both axes turn the relationship into a nearly straight line, summarized by a dashed fit. Color shows World Bank region, an unordered category, and bubble size shows population, so one chart combines three World Bank variables with the victim count. Linear axes were tested first but pushed almost every country into the bottom-left corner, and a chart of medians by income group hid the spread within each group.

*Note, 39 countries with no victims in 2025 cannot be shown on a log scale, and countries with fewer organizations online may be under-counted.*

### 4.5 Patterns in Reported Attacks

*Figure 11: Share of Ransomware Decade incidents matched to Ransomware.live victims where each outcome was reported in the news, 2021 to 2024.*

![Figure 11](img/visualization11.png)

*Figure 11* asks whether news coverage of ransomware has changed. Reports of operational impact fell from 62% to 33%, police involvement from 48% to 22%, encryption from 37% to 16%, and victims refusing to pay from 25% to 8%. Data exfiltration stayed at 69% in both years, which fits a shift from locking files toward pure data theft.

A dumbbell plot is built for before-and-after comparisons: each row is one outcome, the 2021 and 2024 dots are joined by a line, and the 2022 and 2023 dots show whether the change was steady. Year is ordered, so the dots use a light-to-dark blue scale, and rows are sorted by the size of the change. Grouped bars, the first design, needed 32 bars for 8 outcomes and 4 years.

Note, the news coding covers a non-random sample (114 incidents in 2021 and 341 in 2024), so the direction is more reliable than the exact values.

## 5. Findings

**Ransomware is growing through more groups, not busier ones.** Leak-site victims rose from an average of 264 a month in 2022 to 855 in 2026, roughly a threefold increase (*Figure 1*). Almost all of this growth comes from the number of active groups, which grew 3.6 times, while victims per group barely changed (*Figure 2*). Because the ten biggest groups account for less than half of all victims, takedowns of major groups such as LockBit and ALPHV were followed by new groups filling the gap (*Figure 3*).

**Political cyber incidents increasingly target highly connected countries, and fewer are attributed.** The share of EuRepoC incidents hitting a country where more than 80% of people are online rose from 22% in 2011 to 93% in 2024 (*Figure 4*). State and state-affiliated actors made up about two-thirds of incidents in 2019 and 2020, but by 2024 almost 60% of incidents had no attributed attacker (*Figure 6*).

**Ransomware is more severe and concentrated in a few sectors.** The median ransomware incident scores 4 on EuRepoC's intensity scale, twice the median of other incidents *(Figure 7*). Manufacturing, technology, and professional services together account for about half of 2025 leak-site victims with a known sector (*Figure 8*).

**Adjusting for size changes the geography.** The United States has by far the most victims in raw counts, but per person, small wealthy countries such as Singapore and Canada rank highest, while populous countries such as India fall to the bottom (*Figure 9*). Victims per person rise closely with national wealth (*Figure 10*).

**News coverage points to a shift toward data theft.** Reports of encryption and operational impact roughly halved between 2021 and 2024, while reports of data exfiltration stayed at 69% (*Figure 11*).

## 6. Conclusion

These findings suggest that ransomware is becoming a broader and more fragmented problem. Because growth comes from new groups rather than larger ones, removing individual groups has had only a short-term effect on the total number of victims. Wealthy, highly connected countries carry the greatest burden per person, which fits the financial motive behind ransomware.

The analysis has several limitations. Leak sites only show victims that gangs choose to publish, and Ransomware.live's monitoring has expanded over time, so part of the growth may reflect better tracking. Victim countries are only reliably recorded from 2024 onward, which limits country comparisons to recent years. EuRepoC records only publicly reported, politically significant incidents, ends in 2024, and shows a jump in coverage in 2023. Recent incidents also have had less time to be attributed. Finally, the datasets overlap little: only about 15% of EuRepoC's ransomware incidents from 2022 to 2024 appear on a leak site, so the sources describe different parts of the threat.

Future work could add a measure of national cyber readiness, such as the ITU Global Cybersecurity Index, to test whether better-prepared countries see fewer victims per person. It could also build a shared sector classification to compare criminal and state-linked targeting directly, or add MITRE ATT&CK data to profile the techniques of state-linked groups.

## 7. References

-   European Repository of Cyber Incidents (EuRepoC). (2025). *Global Dataset of Cyber Incidents (Version 1.3)* [Data set]. Zenodo. https://zenodo.org/records/14965395

-   Mousqueton, J. *Ransomware.live* [Data set]. Retrieved November 16, 2026, from https://www.ransomware.live

-   World Bank. (2026). *World Development Indicators: Population, total (SP.POP.TOTL); GDP per capita, current US\$ (NY.GDP.PCAP.CD); Individuals using the Internet, % of population (IT.NET.USER.ZS)* [Data set]. Retrieved November 16, 2026, from https://data.worldbank.org

-   Ransomware Decade. (2025). *The Ransomware Decade: incidents.csv and schema.json* [Data set]. Zenodo, record 15571866. https://zenodo.org/records/15571866 (CC BY-NC-ND 4.0)

-   LockBit disrupted (Operation Cronos, 19 to 20 February 2024): World Economic Forum, "LockBit: how an international operation seized control of 'the world's most harmful cybercrime group'", https://www.weforum.org/stories/2024/02/lockbit-ransomware-operation-cronos-cybercrime/

-   ALPHV/BlackCat exit scam (early March 2024): Krebs on Security, "BlackCat ransomware group implodes after apparent \$22m ransom payment by Change Healthcare", https://krebsonsecurity.com/2024/03/blackcat-ransomware-group-implodes-after-apparent-22m-ransom-payment-by-change-healthcare/

-   RansomHub goes offline (1 April 2025): The Hacker News, "RansomHub went dark April 1, affiliates...", https://thehackernews.com/2025/04/ransomhub-went-dark-april-1-affiliates.html

-   Number of active leak sites and market fragmentation: Check Point Research, "The State of Ransomware Q3 2025", https://research.checkpoint.com/2025/the-state-of-ransomware-q3-2025/
