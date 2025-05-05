In this page, we explore our findings from the Chi-Squared Test Results. We divided the existing dataset into 2023 and 2024. We did this because we wanted to see the different trends of each different year, which are presented as follows.

## `STM` vs `FanSegment`
We started off by performing a Chi-Squared Test on comparing the `STM` against the `FanSegment` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** there is no association between STM and FanSegment
- **Alternative Hypothesis:** there is an association between STM and FanSegment

For the 2023 datasets, these are the following conclusions we had arrived at:
* A vs C, D, E, F, G, Limited Data
* B vs C, D, E, F, G, Limited Data
* C vs F, G
* D vs F, G
* E vs G
* F vs G, Limited Data
* G vs everyone (except F already counted)
FanSegment G is the most distinct — significantly different from all other segments in terms of STM rates.

For the 2024 datasets, these are the following conclusions we had arrived at:
* A vs B, C, D, E, F, G
* B vs C, D, E, F, G, Limited Data
* C vs G, Limited Data
* D vs F, G, Limited Data
* E vs F, G, Limited Data
* F vs G, Limited Data
* G vs everyone (A–F, Limited Data)
G is very distinct, followed closely by F and Limited Data — major contributors to the overall association.

Overall, in both years, Segment G consistently showed significant differences from all or nearly all other segments, indicating it has a distinct STM membership profile. Segment F also differed significantly from many others, especially in 2024.

## `FanSegment` vs `GameTier`
We started off by performing a Chi-Squared Test on comparing the `FanSegment` against the `GameTier` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** there is no association between GameTier and FanSegment
- **Alternative Hypothesis:** there is an association between GameTier and FanSegment

For the 2023 datasets, these are the following conclusions we had arrived at:
- C vs A, B 
- E vs C 
- F vs C, D 
- G vs F 

For the 2024 datasets, these are the following conclusions we had arrived at:
- B vs A 
- C vs A 
- D vs A 
- E vs A 
- F vs A 
- G vs A, B, D, E

In both years, every pairwise comparison between game tiers A–D shows statistically significant differences in the fan segment composition.

## `SocialMediaEngagement` vs `GameTier`
We started off by performing a Chi-Squared Test on comparing the `SocialMediaEngagement` against the `GameTier` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** there is no association between SocialMediaEngagement and GameTier
- **Alternative Hypothesis:** there is an association between SocialMediaEngagement and GameTier

For the 2023 datasets, these are the following conclusions we had arrived at:
- A vs D 
- B vs C 
- C vs D 

For the 2024 datasets, these are the following conclusions we had arrived at:
- A vs D 
- B vs D 
- C vs D 

In 2023, significant differences were seen between A vs D, B vs C, and C vs D — with Tier C standing out. In 2024, significant differences were found between D and all other tiers (A, B, C), suggesting Tier D draws a notably different engagement profile.

## `STM` vs `GameTier`
We started off by performing a Chi-Squared Test on comparing the `STM` against the `GameTier` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** there is no association between STM and GameTier
- **Alternative Hypothesis:** there is an association between STM and GameTier

For the 2023 datasets, these are the following conclusions we had arrived at:
- None 

For the 2024 datasets, these are the following conclusions we had arrived at:
- A vs B 
- A vs C 
- A vs D 
- B vs C 
- B vs D 
- C vs D 

In 2023, the association was weak — no individual tier comparisons were statistically significant after correction. In 2024, all game tier comparisons showed highly significant differences, indicating a clear and strong pattern in how STMs attend games across tiers.