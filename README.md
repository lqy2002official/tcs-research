# Theory of computing research drafts

**Qingyuan Li**

Version 1.1 · 11 manuscripts · 97 pages

These drafts have not been peer reviewed. Each paper includes its proofs, references and a disclosure of substantive AI assistance. The results are offered for scrutiny. Priority and originality have not been independently established.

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

## Verify this version

The [original v1 release](https://github.com/lqy2002official/tcs-research/releases/tag/v1) preserves the unsigned manuscripts. Version 1.1 adds the author name to each title page and PDF metadata and updates the version number. The body of each manuscript is unchanged.

The [v1.1 release](https://github.com/lqy2002official/tcs-research/releases/tag/v1.1) records the public release time and fixes the PDF files for this version. The release time establishes when this snapshot was public. It does not establish when a result was first discovered.

Download the PDFs and [SHA256SUMS](SHA256SUMS) into one directory and run `sha256sum -c SHA256SUMS`. On Windows, compare the output of `Get-FileHash -Algorithm SHA256 *.pdf` with the same manifest. The checksums cover the exact published PDFs. The standalone scripts for illustrative experiments are outside this manuscript archive.
