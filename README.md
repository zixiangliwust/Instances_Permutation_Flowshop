# Instances_permutation_flowshop
Instances for the permutation flowshop scheduling problem (PFSP) to minimize the makespan and (or) the total flowtime  

This repository ships the 600 machine-major benchmark tables that the flowshop literature works on - the 120 Taillard instances of [1] and the 480 "VFR" instances of the hard benchmark in [2] - split into `Instances_taillard/` (120), `Instances_vrf_small/` (240) and `Instances_vrf_large/` (240). Section 1 maps the literature of these cases: who defined them, what each study contributes, and which folder each one governs. Sections 2-6 record the problem, the file layout, the objectives and the provenance.

> **Status of this repository: complete set.** All 600 instance files are included, three top-level folders, no renaming of the published tables. No provenance manifest ships with this repository; the dimensions, the registered best-known values and the sources are recorded in prose in sections 3, 5 and 6.

## 1) Literature of the cases

| # | study | what it contributes to these 600 files | folder governed |
|---|---|---|---|
| [1] | Taillard 1993, *Benchmarks for basic scheduling problems* | Publishes the standard Taillard set: 12 `(n, m)` sizes × 10 replicates, with the random seeds and the reference upper bounds. The three classics `ta01`-`ta03` are its 20-job 5-machine tables. | `Instances_taillard/` |
| [2] | Vallada, Ruiz & Framinan 2015, *New hard benchmark for flowshop scheduling problems minimising makespan* | Defines the hard benchmark: 240 large (up to 800 jobs × 60 machines) and 240 small instances, built to be comprehensive, statistically analysable and discriminative. The trailing `_Gap` in the file names is its own marker. | `Instances_vrf_small/`, `Instances_vrf_large/` |
| [3] | Libralesso, Focke, Secardin & Jost 2022, *Iterative beam search algorithms for the permutation flowshop* | The anytime tree-search study these files serve: a solution checker, a flowtime solver (guides `Fg3` / `Fg4`) and a makespan solver (forward or bidirectional node, guides `g1`-`g4`), run under a time limit; it reports new best-so-far solutions (101 on VFR makespan, 51 on Taillard flowtime) and ships 4,336 reproduction artifacts upstream. | all |
| [7] | Taillard 1990, *Some efficient heuristic methods for the flow shop sequencing problem* | The random-generation scheme (uniform sampling range, seeds) used to build the Taillard tables, and the heuristic study that turned them into a benchmark. | `Instances_taillard/` |
| [8] | Beasley 1990, *OR-Library: distributing test problems by electronic mail* | The mail-based distribution that circulated the Taillard tables; the usual second source when the data have to be re-sourced independently. | `Instances_taillard/` |
| [4] | Johnson 1954, *Optimal two- and three-stage production schedules with setup times included* | Introduces the flow-shop model: every job visits the machines in the same order, which is what the permutation constraint later fixes. | model |
| [5] | Ignall & Schrage 1965, *Application of the branch and bound technique to some flow-shop scheduling problems* | First exact branch-and-bound for the permutation variant; the exact reference that makes the small VFR group useful for optimality studies. | exact method |
| [6] | Nawaz, Enscore & Ham 1983, *A heuristic algorithm for the m-machine, n-job flow-shop sequencing problem* | NEH, the construction heuristic that every makespan table is measured against. | baseline heuristic |

- **Reading order for a data user.** [1] for the Taillard tables and their upper bounds, [2] for the VFR hard benchmark and its design rationale, [7] for how the Taillard tables were generated, [8] for an independent source of the same numbers, [3] for the solver surface and the reference results on all 600.
- **Reading order for a modelling user.** [4] for the model, [5] for exact resolution, [6] for the baseline heuristic, then [2] [3] for how far heuristics reach on the hard cases.
- **What the literature does not give you here.** No best-known-value table is shipped: this repository registers a makespan for three files only (`tai20_5_0` = 1278, `tai20_5_1` = 1359, `tai20_5_2` = 1081, section 5), so results must be read from [1] [2] [3] and the maintained bound databases, not inferred from the shipped files.
- **A differently organized mirror.** `js-aguiar/permutation-flowshop` publishes the same 600 tables as `benchmark instances/taillard instances/ta001`-`ta120` (Taillard's official numbering, job-major `machine time` pairs) plus `benchmark instances/vrf instances/{Small,Large}/`; section 3 records the name mapping between the two layouts.

## 2) Problem

Given `n` jobs and `m` machines, every job visits the machines in the same order `M1 -> M2 -> ... -> Mm`, no machine processes more than one job at a time, and all jobs share a single permutation. The task is to choose that permutation so that

- **makespan** `Cmax` is minimized (`Cmax` = completion time of the last job on the last machine), and/or
- **flowtime** `F = sum_k C_k` (total completion time) is minimized.

Both objectives are registered here. The model is due to [4], the permutation variant was first solved exactly by the branch-and-bound scheme of [5], the problem is strongly NP-hard already for two machines, and the construction heuristic of [6] set the baseline that later flowtime and makespan studies are measured against.

## 3) Instance sets

Counts are those measured on the three instance folders shipped here (recursive `*.txt` count over `Instances_taillard/` + `Instances_vrf_small/` + `Instances_vrf_large/` = **600**, re-measured 2026-12-31 from the files themselves):

| group | files | naming | jobs | machines | origin |
|---|---|---|---|---|---|
| `Instances_taillard/` | 120 | `tai<n>_<m>_<i>.txt` | 20, 50, 100, 200, 500 | 5, 10, 20 | [1] |
| `Instances_vrf_small/` | 240 | `VFR<n>_<m>_<i>_Gap.txt` | 10, 20, 30, 40, 50, 60 | 5, 10, 15, 20 | [2] |
| `Instances_vrf_large/` | 240 | `VFR<n>_<m>_<i>_Gap.txt` | 100, 200, 300, 400, 500, 600, 700, 800 | 20, 40, 60 | [2] |

- The `Instances_taillard/` group covers **12** `(n, m)` combinations with **10** replicates each (`<i>` = 0-9): `tai20_5`, `tai20_10`, `tai20_20`, `tai50_5`, `tai50_10`, `tai50_20`, `tai100_5`, `tai100_10`, `tai100_20`, `tai200_10`, `tai200_20`, `tai500_20`. The random-generation scheme and the uniform sampling range used to build these tables are those described in [7].
- Both VFR groups cover **24** `(n, m)` combinations with **10** replicates each (`<i>` = 1-10); the trailing `_Gap` marker belongs to the file names of [2] and is preserved verbatim.
- Across all 600 files the job count spans **10-800** (14 distinct values), the machine count is one of **{5, 10, 15, 20, 40, 60}**, and **51** distinct `(n, m)` pairs occur (basis: the `n m` header line of each of the 600 files, re-measured 2026-12-31).
- On disk the data sits in three flat folders - one per published group, at the repository root and named `Instances_<family>`. No instance file was renamed when the folders were reorganized on 2026-12-31, so a file's identity is its folder plus its file name, for example `Instances_vrf_large/VFR800_60_9_Gap.txt`. The 120 Taillard files were re-spaced the same day to the VFR convention - no leading blank, single blank between values, one trailing blank per data row, CRLF, final newline - with the printed values untouched.
- The three classics `ta01`-`ta03` of [1] are not carried as a separate group. Their tables are identical (whitespace aside) to `Instances_taillard/tai20_5_0.txt`-`tai20_5_2.txt`, so they are addressed through those names; section 5 registers their known makespans on them.
- Mapping to the `js-aguiar/permutation-flowshop` layout: `tai20_5_0` = `ta001`, `tai20_10_0` = `ta011`, `tai50_5_0` = `ta031`, `tai500_20_9` = `ta120` (group order follows the Taillard numbering); the VFR file names are the same in both layouts.

## 4) File format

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

## 5) Objectives, reference solver surface and best-known values

- Reference solver surface of [3]: three executables - a solution **checker**, a **flowtime** solver (guide variants `Fg3` / `Fg4`) and a **makespan** solver (forward or bidirectional node, guides `g1`-`g4`) - run under an anytime time limit, each writing a `.sol` permutation plus a `.json` search-statistics file. The upstream distribution carries **4,336** reproduction artifacts (`2,160` `.json` + `2,160` `.sol` + `16` `.txt`) organized by objective x guide.
- Best-known values must be read from the original publications and from the maintained bound databases, not from this folder. This repository registers a value for **3** files only (`tai20_5_0` = 1278, `tai20_5_1` = 1359, `tai20_5_2` = 1081, objective `makespan`; these are the classics `ta01`-`ta03` of [1]); no flowtime value is registered for any of the 600 and the remaining 597 files are shipped with no value attached. That must not be read as "no best known solution exists".

## 6) Data availability and licensing

- **All instances are included.** `Instances_taillard/` carries the 120 Taillard tables and `Instances_vrf_small/` + `Instances_vrf_large/` the 480 VFR tables, completing the 600-file set of section 3. The files keep their published names, so a file's identity is its folder path (for example `Instances_vrf_large/VFR800_60_9_Gap.txt`). The 2026-12-31 reorganization was performed with `git mv` and left the 480 VFR tables byte-untouched; the 120 Taillard files were then re-spaced to the VFR convention, values unchanged. All 600 were re-validated (header `n m`, exactly `n*m` non-negative integers per file, 600/600 clean). No `manifest_cpp.csv` is carried here - that CSV was derived metadata rather than instance data, and the figures it held are reproduced from the files themselves in sections 3 and 5. The consuming solver project resolves its default instance directory into this repository (`IISO_PFSP_INSTANCES` overrides it).
- **Provenance, and a caveat to read before citing the data.** The numerical tables originate in [1] and [2], generated as described in [7], and are widely mirrored in public benchmark repositories such as the OR-Library of [8]. All 600 files were copied from the `insts/` directory of **`librallu/dogs-pfsp`, a GNU GPL v3 distribution**, and the 1.0.0 copy was MD5-verified 600/600 against that tree; the 480 VFR files are still byte-identical to it, while the 120 Taillard files now differ from upstream only in spacing - the right-aligned three-column padding was replaced by single blanks on 2026-12-31, with the token sequence of every file asserted identical before and after - so they are value-identical rather than byte-identical. The earlier `librallu/cats-pfsp` repository named in the 1.0.0 documentation is dead; `dogs-pfsp` carries the same `insts/` tree. Published benchmark tables and a byte-identical copy routed through a GPL archive are not the same thing, so anyone needing a clean provenance chain should re-source the tables from [1] [2] [8] and re-run the checks of `Format_Standard/统一格式规范.md` section 5 before relying on them.
- The `LICENSE` of this repository is MIT and covers the documentation and the formatting tooling of `Format_Standard/`. It is not a claim that the benchmark tables were authored here; [1] [2] and [7] hold that credit and should be cited for the data.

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

- [Format_Standard/统一格式规范.md](Format_Standard/统一格式规范.md) — file layout, naming rules and validation checklist
- [CHANGELOG.md](CHANGELOG.md) — version history and changelog
- [VERSION](VERSION) — current version
- [LICENSE](LICENSE) — license

**Maintainer:** IISO Team ｜ **Version:** 1.2.0 ｜ **Last Updated:** 2026-12-31
