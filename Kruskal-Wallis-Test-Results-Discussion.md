In this page, we explore our findings from the Kruskal Wallis Results. We divided the existing dataset into 2023 and 2024. We did this because we wanted to see the different trends of each different year, which are presented as follows. We also performed a post-hoc test is the result was singificant.

## `AvgSpend` vs `FanSegment`
We started off by performing a Kruskal Wallis test on comparing the `AvgSpend` against the `FanSegment` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** the distribution of average spending is the same across all segments
- **Alternative Hypothesis:** atleast one fan segment has a different distribution of average spending compared to others

For the 2023 datasets, these are the following conclusions we had arrived at:
* Fan segment F spends significantly differently than segments A, B, C, and D
* Fan segment G spends significantly differently than segments A, B, C, D, and E
* Limited Data differs from B, F, and G

For the 2024 datasets, these are the following conclusions we had arrived at:
Fan segment G differs significantly from all other segments
* E vs A, C, and D show significant differences
* F vs A and D show significant differences
* Limited Data group differs significantly from B, E, F, and G

![image](https://github.com/user-attachments/assets/31a9e949-6c64-4374-95d1-6777b47f6ff5)
![image](https://github.com/user-attachments/assets/b9990554-10bc-47e6-b962-56e971892dd0)

## `SocialMediaEngagement` vs `BasketballPropensity`
We started off by performing a Kruskal Wallis test on comparing the `SocialMediaEngagement` against the `BasketballPropensity` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** the distribution of average propensity is the same across all engagement groups
- **Alternative Hypothesis:** atleast one engagement category has a different distribution of propensity compared to others

Once we performed the Kruskal Wallis test, we found that there was no statistical significance, which meant that we had failed to reject the null hypothesis as there was statistical evidence to prove that the distribution of average propensity is the same across all engagement groups

## `FanSegment` vs `DistanceToArena`
We started off by performing a Kruskal Wallis test on comparing the `FanSegment` against the `DistanceToArena` feature. Hence, we set the null and alternative hypothesis as follows:
 - **Null Hypothesis:** the distribution of distance to arena is the same across all fan segment groups
 - **Alternative Hypothesis:** atleast one fan segment has a different distribution of distance compared to others

For the 2023 datasets, these are the following conclusions we had arrived at:
* Segment C significantly differs from A and B
* Segment D differs from A
* Segment E differs from A
* Segment B differs from A
* Limited Data differs from A and B
* No significant differences were found involving segments F or G

For the 2024 datasets, these are the following conclusions we had arrived at:
* Segments B, C, D, E, F, and G all differ significantly from segment A
* C differs from B, F differs from C, D, and E, and G differs from A, B, and F
* The Limited Data group differs significantly from all other segments

## `AvgSpend` vs `SocialMediaEngagement`
We started off by performing a Kruskal Wallis test on comparing the `AvgSpend` against the `SocialMediaEngagement` feature. Hence, we set the null and alternative hypothesis as follows:
 - **Null Hypothesis:** the distribution of average spending is the same across all engagement groups
 - **Alternative Hypothesis:** atleast one engagement has a different distribution of average spending compared to others

Once we performed the Kruskal Wallis test, we found that there was no statistical significance, which meant that we had failed to reject the null hypothesis as there was statistical evidence to prove that the distribution of average spending is the same across all engagement groups.

## `FanSegment` vs `GamesAttended`
We started off by performing a Kruskal Wallis test on comparing the `FanSegment` against the `GamesAttended` feature. Hence, we set the null and alternative hypothesis as follows:
 - **Null Hypothesis:** the distribution of games attended is the same across all fan segment groups
 - **Alternative Hypothesis:** atleast one fan segment has a different distribution of games attended compared to others

For the 2023 datasets, these are the following conclusions we had arrived at:
* Segments D, F, and G attend significantly different numbers of games compared to several others
* G is notably distinct from A through E
* F differs from A, B, C, and E
* Limited Data differs significantly from all other segments

For the 2024 datasets, these are the following conclusions we had arrived at:
* Segment C differs from A
* Segment D differs from A and B
* Segment E differs from A and B
* Segment F differs from D and E
* Segment G differs significantly from all other segments
* Limited Data differs significantly from every segment (A–G)

## `DistanceToArena` vs `GameTier`
We started off by performing a Kruskal Wallis test on comparing the `DistanceToArena` against the `GameTier` feature. Hence, we set the null and alternative hypothesis as follows:
 - **Null Hypothesis:** the distribution of DistanceToArena is the same across all tier groups
 - **Alternative Hypothesis:** atleast one tier group has a different distribution of DistanceToArena compared to others

For the 2023 datasets, these are the following conclusions we had arrived at:
* Tier B differs from A
* Tier C differs from A and B
* Tier D differs from A and C
* No significant difference was observed between Tiers D and B

For the 2024 datasets, these are the following conclusions we had arrived at:
* Tier C differs significantly from both A and B
* Tier D differs significantly from B and C
* No significant differences were found between Tiers A and B, or A and D

## `GamesAttended` vs `FanSegment`
We started off by performing a Kruskal Wallis test on comparing the `GamesAttneded` against the `FanSegment` feature. Hence, we set the null and alternative hypothesis as follows:
 - **Null Hypothesis:** the distribution of GamesAttended is the same across all tier groups
 - **Alternative Hypothesis:** atleast one FanSegment group has a different distribution of GamesAttended compared to others

For the 2023 datasets, these are the following conclusions we had arrived at:
* Most segment pairs differ significantly in GamesAttended
* Notably, E vs A, F vs D, and C vs E show no significant difference
* Segments G, F, and D consistently show significant differences from nearly all others
* The Limited Data group is significantly different from all other segments

For the 2024 datasets, these are the following conclusions we had arrived at:
* All pairs of segments differ significantly, except G vs E
* Segments G, F, and C exhibit strong differences with nearly every other group
* The Limited Data group is significantly different from all other segments
