# Instances_PFSP
Instances for the permutation flowshop scheduling problem (PFSP) to minimize the makespan and (or) the total flowtime  
This instance set ships the 603 machine-major text files used by the anytime tree-search study in [3]: the 120 Taillard instances of [1] and the 480 "VFR" instances of the hard benchmark in [2] (240 large + 240 small), together with the three classic files `ta01`-`ta03`. To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to the source publications [1] [2] [3].

> **Status of this repository: complete set.** All 603 instance files are included - the 600 upstream files under `Instances_cats_pfsp/` and the three classics under `Instances_taillard_classic/`. No provenance manifest ships with this repository; sections 2, 4 and 5 record the dimensions, the registered best-known values and the sources in prose. Sections 4 and 5 record what is verified, what is not, and the licensing caveat attached to the data.

## 1) Problem

Given `n` jobs and `m` machines, every job visits the machines in the same order `M1 -> M2 -> ... -> Mm`, no machine processes more than one job at a time, and all jobs share a single permutation. The task is to choose that permutation so that

- **makespan** `Cmax` is minimized (`Cmax` = completion time of the last job on the last machine), and/or
- **flowtime** `F = sum_k C_k` (total completion time) is minimized.

Both objectives are registered here. The flow-shop sequencing model is due to [4]; the permutation variant was first solved exactly by the branch-and-bound scheme of [5], and the problem is strongly NP-hard already for two machines. The construction heuristic of [6] established the baseline that later flowtime and makespan studies are measured against.

## 2) Instance sets

Counts are those measured on the two instance folders shipped here (recursive `*.txt` count over `Instances_cats_pfsp/` + `Instances_taillard_classic/` = **603**, re-measured 2026-11-27 from the files themselves):

| group | files | naming | jobs | machines | origin |
|---|---|---|---|---|---|
| `Instances_taillard_classic/` | 3 | `ta01.txt` ... `ta03.txt` | 20 | 5 | [1] |
| `Instances_cats_pfsp/Taillard/` | 120 | `tai<n>_<m>_<i>.txt` | 20, 50, 100, 200, 500 | 5, 10, 20 | [1] |
| `Instances_cats_pfsp/Small/` | 240 | `VFR<n>_<m>_<i>_Gap.txt` | 10, 20, 30, 40, 50, 60 | 5, 10, 15, 20 | [2] |
| `Instances_cats_pfsp/Large/` | 240 | `VFR<n>_<m>_<i>_Gap.txt` | 100, 200, 300, 400, 500, 600, 700, 800 | 20, 40, 60 | [2] |

- The `Taillard/` group covers **12** `(n, m)` combinations with **10** replicates each: `tai20_5`, `tai20_10`, `tai20_20`, `tai50_5`, `tai50_10`, `tai50_20`, `tai100_5`, `tai100_10`, `tai100_20`, `tai200_10`, `tai200_20`, `tai500_20`. The random-generation scheme and the uniform sampling range used to build these tables are those described in [7].
- Both VFR groups cover **24** `(n, m)` combinations with **10** replicates each; the trailing `_Gap` marker belongs to the file names of [2] and is preserved verbatim.
- Across all 603 files the job count spans **10-800** (14 distinct values), the machine count is one of **{5, 10, 15, 20, 40, 60}**, and **51** distinct `(n, m)` pairs occur (basis: the `n m` header line of each of the 603 files, re-measured 2026-11-27).
- On disk the data sits in two folders. `Instances_cats_pfsp/` is a verbatim copy of `cats-pfsp-master/insts/` and keeps the upstream `Taillard/`, `Small/` and `Large/` sub-structure (120 / 240 / 240 files, 13.5 MB); `Instances_taillard_classic/` holds `ta01.txt`, `ta02.txt`, `ta03.txt`, the three 20-job 5-machine classics that the upstream `insts/` tree does not carry.

## 3) File format

One instance per plain-text file, machine-major, whitespace separated:

```
<n> <m>
p11 p12 ... p1n        <- machine 1: processing time of every job
p21 p22 ... p2n        <- machine 2
...
pm1 pm2 ... pmn        <- machine m
```

- Line 1 is the header `n m` (jobs, machines).
- Exactly `m` rows follow, each holding exactly `n` non-negative integers: a row is one machine, a column is one job.
- Trailing blanks and blank lines are tolerated by the reader; there is no tag block and no terminator token, unlike the ALBP instance family that uses `<tag>` lines and a single `<end>`.
- The conventions and the validation rules are written up in [Format_Standard/统一格式规范.md](Format_Standard/统一格式规范.md).

## 4) Objectives, reference solver surface and best-known values

- Reference solver surface of [3]: three executables - a solution **checker**, a **flowtime** solver (guide variants `Fg3` / `Fg4`) and a **makespan** solver (forward or bidirectional node, guides `g1`-`g4`) - run under an anytime time limit, each writing a `.sol` permutation plus a `.json` search-statistics file. The upstream distribution carries **4,336** reproduction artifacts (`2,160` `.json` + `2,160` `.sol` + `16` `.txt`) organized by objective x guide.
- Best-known values must be read from the original publications and from the maintained bound databases, not from this folder. This repository registers a value for **3** files only (`ta01` = 1278, `ta02` = 1359, `ta03` = 1081, objective `makespan`); no flowtime value is registered for any of the 603 and the remaining 600 files are shipped with no value attached. That must not be read as "no best known solution exists".

## 5) Data availability and licensing

- **All instances are included.** `Instances_cats_pfsp/` carries the 600 upstream files and `Instances_taillard_classic/` the three classics, completing the 603-file set of section 2. The grouped entries keep the upstream three-level layout, so a file's identity is its folder path (for example `Instances_cats_pfsp/Large/VFR800_60_9_Gap.txt`); all 603 were re-checked by MD5 against the folders as shipped. No `manifest_cpp.csv` is carried here - that CSV was derived metadata rather than instance data, and the figures it held are reproduced from the files themselves in sections 2 and 4. The consuming solver project resolves its default instance directory into this repository (`IISO_PFSP_INSTANCES` overrides it).
- **Provenance, and a caveat to read before citing the data.** The numerical tables originate in [1] and [2], generated as described in [7], and are widely mirrored in public benchmark repositories such as the OR-Library of [8]. `Instances_cats_pfsp/` is a direct verbatim copy of the `insts/` directory of **`librallu/cats-pfsp`, a GNU GPL v3 distribution** - re-checked after the copy by MD5, 600/600 identical. Only `Instances_taillard_classic/` (3 files) reaches this repository by a different, non-GPL route. Published benchmark tables and a byte-identical copy routed through a GPL archive are not the same thing, so anyone needing a clean provenance chain should re-source the tables from [1] [2] [8] and re-run the checks of `Format_Standard/统一格式规范.md` section 5 before relying on them.
- The `LICENSE` of this repository is MIT and covers the documentation and the formatting tooling of `Format_Standard/`. It is not a claim that the benchmark tables were authored here; the three source publications [1] [2] and [7] hold that credit and should be cited for the data.

References:  
[1] Eric Taillard. Benchmarks for basic scheduling problems. European Journal of Operational Research, 1993, 64(2):278-285. doi:10.1016/0377-2217(93)90182-M  
[2] Eva Vallada, Rubén Ruiz, José M. Framinan. New hard benchmark for flowshop scheduling problems minimising makespan. European Journal of Operational Research, 2015, 240(3):666-677. doi:10.1016/j.ejor.2014.07.033  
[3] Luc Libralesso, Pablo Andres Focke, Aurélien Secardin, Vincent Jost. Iterative beam search algorithms for the permutation flowshop. European Journal of Operational Research, 2022, 301(1):217-234. doi:10.1016/j.ejor.2021.10.015  
[4] Selmer Martin Johnson. Optimal two- and three-stage production schedules with setup times included. Naval Research Logistics Quarterly, 1954, 1(1):61-68. doi:10.1002/nav.3800010110  
[5] Edward Ignall, Linus Schrage. Application of the branch and bound technique to some flow-shop scheduling problems. Operations Research, 1965, 13(3):400-412. doi:10.1287/opre.13.3.400  
[6] Muhammad Nawaz, E. Emory Enscore Jr., Inyong Ham. A heuristic algorithm for the m-machine, n-job flow-shop sequencing problem. Omega, 1983, 11(1):91-95. doi:10.1016/0305-0483(83)90088-9  
[7] Eric Taillard. Some efficient heuristic methods for the flow shop sequencing problem. European Journal of Operational Research, 1990, 47(1):65-74. doi:10.1016/0377-2217(90)90090-X  
[8] John E. Beasley. OR-Library: distributing test problems by electronic mail. Journal of the Operational Research Society, 1990, 41(11):1069-1072. doi:10.1057/jors.1990.166  



---

## Document Index

- [CHANGELOG.md](CHANGELOG.md) — version history and changelog
- [VERSION](VERSION) — current version
- [LICENSE](LICENSE) — license

**Maintainer:** IISO Team ｜ **Version:** 1.0.0 ｜ **Last Updated:** 2026-11-27
