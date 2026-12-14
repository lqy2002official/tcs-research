# Theory of computing research drafts

**Qingyuan Li**

Version 2 · 21 manuscripts · 193 pages

These research drafts have not been peer reviewed. Each manuscript discloses substantive AI assistance. The mathematical arguments and computational certificates are open for examination. Neither originality nor priority has been independently established.

## New in version 2

Ten manuscripts · 96 pages

| Manuscript | Main result | Pages |
| --- | --- | ---: |
| [Dynamic Approximation Schemes for Weighted Interval Cover and Hitting Set](dynamic-interval-schemes.pdf) | Deterministic fully dynamic approximation schemes for weighted interval cover and hitting set with unrestricted nonnegative prices. | 12 |
| [A 23/24 Maximin Share Guarantee for Three Agents and Sharp Ten-Item Bounds](three-agent-goods.pdf) | A computer-assisted 23/24 guarantee for arbitrary additive goods and sharp bounds of 39/40 for goods and 44/43 for chores with up to ten items. | 12 |
| [A 24/23 Minimax Share Guarantee for Three Agents Dividing Chores](three-agent-chores-enhanced.pdf) | A 24/23 guarantee for three agents with additive costs and a sharp 21/20 limit for allocating whole intersections of two minimax partitions. | 8 |
| [Maximin Share Guarantees for Four Agents with Two or Three Valuation Types](four-agent-shares.pdf) | A 12/13 guarantee when two agents share a maximin partition, and a sharp 20/21 bound for two valuation types and up to twelve goods. | 8 |
| [Coordinated Disposal for Online Matching on Forests](coordinated-forest-matching.pdf) | A randomized guarantee of 8 − 3√6 for unweighted matching with free disposal under arbitrary forest edge arrivals. | 10 |
| [Six Schedules Suffice for Online Matching with Reuse after Three Slots](three-slot-reuse.pdf) | An optimal expected ratio of 13/18 for unweighted matching with reuse after three slots and sharp bounds for uniform and nonuniform seeds. | 13 |
| [Processing Times and the Width of Optimal Prefix Bands for Weighted Tardy Jobs](processing-time-support.pdf) | Bounds on optimal prefix discrepancies from the processing times and an exact two-machine load imbalance formula when unit jobs are allowed. | 9 |
| [Sharp Prefix Balance on Identical Machines and Algorithms for Weighted Tardy Jobs](parallel-prefix-balance.pdf) | Sharp simultaneous load balance at every prefix and exact algorithms for weighted tardy jobs on identical machines. | 8 |
| [Counting Solvable Subset Sum Instances with One Scheduling Query](counting-by-scheduling.pdf) | One optimum scheduling value recovers the number of solvable Subset Sum instances in a batch. | 9 |
| [The Maximum Positive Sum of a Minimal Zero-Sum Sequence in an Integer Interval](interval-zero-sums.pdf) | The maximum positive sum of a minimal zero-sum sequence in an asymmetric integer interval, including all equality cases. | 7 |

The interval paper covers two optimization problems. The two parallel scheduling papers address different questions, one on algorithms and the other on reductions. The matching guarantees refer to the specific arrival, information and reuse assumptions in each manuscript.

### Checking computer-assisted proofs

The three new fair division papers contain ZIP attachments with proof data and Python checkers. Download the original PDF and use its attachments panel or `pdfdetach -list file.pdf` and `pdfdetach -saveall file.pdf`. Extract each archive in a separate directory. Inspect its contents before running any code. Follow the verification instructions in the paper and keep Python assertions enabled.

The 23/24 theorem for general goods and its simpler 22/23 variant rely on Z3 for linear real arithmetic. Their attachment includes the full input generators, with a separate standard-library checker for the ten-item certificates. The three-slot reuse paper prints its complete verifier on the last three pages. The preceding page explains how to extract the program and reproduce the six uniform-seed checks. These finite checks are part of the proofs.

## Earlier manuscripts

The following eleven files are byte-for-byte identical to the [v1.1 snapshot bearing the author name](https://github.com/lqy2002official/tcs-research/releases/tag/v1.1).

| Manuscript | Main question | Pages |
| --- | --- | ---: |
| [A 21/22 Maximin Share Guarantee for Three Agents](three-agent-mms.pdf) | How much of each agent's maximin share can a single allocation guarantee? Includes an integer certificate and checker. | 12 |
| [Sharp Prefix Proximity for Weighted Tardy Jobs](weighted-tardy-jobs.pdf) | How closely can an optimal integer schedule follow every prefix of a fractional optimum? | 10 |
| [A Fully Dynamic 2-Approximation for Weighted Interval Set Cover](dynamic-interval-cover.pdf) | Can a cover be maintained when both points and weighted intervals change? | 11 |
| [Ordinal Preemptive Matching on Weighted Forests](weighted-forest-matching.pdf) | What can a randomized matching retain when arrivals merge trees? | 8 |
| [Randomization Helps in Online Unbounded Knapsack with Removal](online-unbounded-knapsack.pdf) | Can a randomized policy beat the best deterministic ratio for general values? | 5 |
| [How Often Do Random-Shift Centers Change Under Edge Deletions?](random-shift-centers.pdf) | How much does a fixed sample of shifts change its assignments as distances increase? | 9 |
| [When Does Knowing the Batch Size Help?](frozen-load-snapshots.pdf) | How should a dispatcher use a stale load snapshot under independent or coupled routing? | 7 |
| [Which Edges Need Random Rounding for Quantized Consensus?](quantized-consensus.pdf) | Which rounding directions permit convergence, and how much randomization is needed? | 8 |
| [The Cost of Learning Restart Schedules from Censored Runs](learning-restart-schedules.pdf) | How much training time does adaptive sampling save? | 10 |
| [Moving Vacancies in Online Matching with Two Choices](two-choice-reassignment.pdf) | How many clients can be served with a fixed reassignment budget per arrival? | 8 |
| [Exact Loss Tails for Online Matching with One-Step Resource Blocking](reusable-resources.pdf) | How large can the probability of a given loss be when a resource becomes reusable? | 9 |

## Version history and file integrity

The [original v1 release](https://github.com/lqy2002official/tcs-research/releases/tag/v1) preserves the unsigned manuscripts. Version 1.1 added the author name to the title pages and PDF metadata and updated the version number. The body of each manuscript was unchanged.

See the [release history](https://github.com/lqy2002official/tcs-research/releases) for the public timestamp of each snapshot. A release documents when those files were publicly available. It does not establish a date of discovery.

Download all PDFs and [SHA256SUMS](SHA256SUMS) from the same version into one directory. Run `sha256sum -c SHA256SUMS` or compare the output of `Get-FileHash -Algorithm SHA256 *.pdf` on Windows. The checksums cover the original PDFs, including any embedded proof data. Local working notes and exploratory experiments are outside this archive.
