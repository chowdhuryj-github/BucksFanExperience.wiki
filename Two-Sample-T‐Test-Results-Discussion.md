In this page, we explore our findings from the Two Sample T-Test Results. We divided the existing dataset into 2023 and 2024. We did this because we wanted to see the different trends of each different year, which are presented as follows.

## `STM` vs `DistanceToArena`
We started off by performing a t-test on comparing the `STM` against the `DistanceToArena` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** season ticket members live the same distance or farther from the arena compared to non-season ticket members
- **Alternative Hypothesis:** season ticket members live closer to the arena on average than non-season ticket members

For the 2023 and 2024 dataset, since there is no significant difference, we fail to reject the null hypothesis. As a result, this would mean that the 
average distance to the arena for season ticket and non-season ticket members is the same or greater. 

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/252f7b8d-86a5-4843-b5b3-e5505216bf04" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/92c21814-f4c1-48f2-b688-e5093bcaacfc" width="300"/></td>
  </tr>
</table>

## `STM` vs `BasketballPropensity`
We started off by performing a t-test on comparing the `STM` against the `BasketballPropensity` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** season ticket members have the same or lower average interest in Bucks games than non-season ticket members.
- **Alternative Hypothesis:** Season ticket members have a higher average interest in Bucks games than non-season ticket members.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/0a711531-352b-49a5-903b-f741fb219303" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/02109cbf-f917-46ba-81a4-3ac603b55ba8" width="300"/></td>
  </tr>
</table>

For the 2023 dataset, we fail to reject the null hypothesis, which means that in the 2023 season, both season and non-season ticket members have the same
or lower average interest or greater in Bucks games.

For the 2024 dataset, we fail to reject the null hypothesis, which means that in the 2024 season, both season and non-season ticket members have the same
or lower average interest or greater in Bucks games. 

## `STM` vs `GamesAttended`
We started off by performing a t-test on comparing the `STM` against the `GamesAttended` feature. Hence, we set the null and alternative hypothesis as follows:
- **Null Hypothesis:** both season and non-season ticket members attend the same average or fewer of Bucks games
- **Alternative Hypothesis:** season ticket members have a higher average of games attended than non-season ticket

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/70fe4978-3067-4e41-a37e-6f2ab19bb5a4" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/2cc7d1d8-bb18-4df3-a1d7-491c6a70525f" width="300"/></td>
  </tr>
</table>

For the 2023 dataset, we fail to reject the null hypothesis, which means that in the 2023 season, both season and non-season ticket members had attended the same average or fewer Bucks games.

For the 2024 dataset, we fail to reject the null hypothesis, which means that in the 2024 season, both season and non-season ticket members had attended the same average or fewer Bucks games.