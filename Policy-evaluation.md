# Goal
We would like to compare different policies performance.

### Definitions

 * **Experiment**: English description of what we're trying to do with a given policy
 * **Seed**: each experiment is run multiple times such that we can capture the variability of the results
 * **Checkpoint**: policies are saved at different points in time, and their performance change noticeably across saved instances
 * **Episode**: each evaluation consists of computing the success rate across `560` episodes (I-80 test set)