# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Nothing pending.

## [1.2.0] - 2026-12-31

### Changed
- Project renamed from `Instances_PFSP` to `Instances_Permutation_Flowshop`: the local folder, the GitHub repository, the README title and the `origin` remote all follow the new name. The consumer contract is unchanged - the consuming solver still overrides its default instance directory through the `IISO_PFSP_INSTANCES` environment variable.
- The 120 `Instances_taillard/` files were re-spaced to the whitespace convention already used by `Instances_vrf_small/` and `Instances_vrf_large/`: no leading blank on any line, a single blank between values, one trailing blank per data row, CRLF and a final newline (the upstream three-column right-aligned padding, and the stray trailing blank line in five files, are gone). Only whitespace changed - the token sequence of every file was asserted identical before and after - so the 480 VFR files remain byte-identical to upstream while the 120 Taillard files are value-identical only. README section 3/6 and `Format_Standard/统一格式规范.md` section 4/6 record the new convention and the provenance consequence.
- `VERSION` bumped to `1.2.0` and the README footer follows it.

## [1.1.0] - 2026-12-31

### Changed
- Instance layout reorganized into three top-level folders at the repository root: `Instances_taillard/` (120 files, `tai<n>_<m>_<i>.txt`), `Instances_vrf_small/` (240 files) and `Instances_vrf_large/` (240 files, both `VFR<n>_<m>_<i>_Gap.txt`). The upstream `insts/Taillard|Small|Large` three-level structure and the `Instances_cats_pfsp/` wrapper are gone; the move was done with `git mv`, so no file was renamed or rewritten at this point (`Instances_taillard/` was re-spaced later in 1.2.0).
- Composition drops from 603 to 600 files. The three classics `ta01`-`ta03` are no longer carried separately: their tables are identical (whitespace aside, verified token by token) to `Instances_taillard/tai20_5_0.txt`-`tai20_5_2.txt`, and section 5 of the README now registers their known makespans (1278 / 1359 / 1081) on those files.
- `Format_Standard/统一格式规范.md` section 2 gained a folder column and now states the flat `Instances_<family>` layout; section 5 counts and the section 7 provenance/licensing wording were updated to 600 files and to the `librallu/dogs-pfsp` upstream (`librallu/cats-pfsp` named in 1.0.0 is dead).
- README restructured around the literature: a new section 1 is an annotated table of the eight cited studies (what each contributes to these 600 files and which folder it governs), followed by reading orders for data and modelling users, the best-known-value caveat and the `js-aguiar/permutation-flowshop` name mapping; the remaining sections are problem, instance sets, file format, objectives and provenance, renumbered 2-6 accordingly.
- README section 1 cross-references `js-aguiar/permutation-flowshop`, which publishes the same 600 tables under a different organization (`benchmark instances/taillard instances/ta001`-`ta120` with Taillard's official numbering and job-major `machine time` pairs, plus `benchmark instances/vrf instances/{Small,Large}/`); section 3 records the name mapping between the two layouts.

## [1.0.0] - 2026-11-27

### Added
- Initial registration of the permutation flowshop scheduling problem (PFSP) benchmark layout: the 603-file composition (3 classic Taillard + 120 `Taillard/` + 240 `Small/` + 240 `Large/` VFR), the makespan and flowtime objectives, and the references for the original instance publications.
- `Instances_cats_pfsp/`: the 600-file upstream tree, copied verbatim from `cats-pfsp-master/insts/` with its `Taillard/` (120), `Small/` (240) and `Large/` (240) sub-structure; re-verified after the copy by MD5, 600/600 identical.
- `Instances_taillard_classic/`: `ta01.txt`, `ta02.txt`, `ta03.txt` - the three classics the upstream `insts/` tree does not carry. With the folder above they complete the registered 603-file set.
- Provenance lives in `README.md` sections 2, 4 and 5 rather than in a CSV: no `manifest_cpp.csv` is shipped, because that file was derived metadata about the instances and not instance data. The dimensions and the three registered makespans are stated there and were re-measured from the instance headers on 2026-11-27.
- `Format_Standard/统一格式规范.md` - the machine-major `n m` + `m` rows layout, the file-naming conventions of the three published groups, the validation rules and the provenance/licensing rules recorded in README section 5.
- Documentation set for this repository: README.md, CHANGELOG.md (this file), a single-line VERSION, LICENSE (MIT) and .gitignore.

### Changed
- README sections 2, 4 and 5 now describe the shipped `Instances_cats_pfsp/` and `Instances_taillard_classic/` folders instead of a registration-only folder, and record the measured fact that 600 of the 603 files are byte-identical to the GNU GPL v3 upstream `librallu/cats-pfsp/insts/`.
- Reference list extended to 8 entries (Johnson 1954, Ignall & Schrage 1965, Nawaz-Enscore-Ham 1983, Taillard 1990, Beasley 1990) and renumbered to first-appearance order.
