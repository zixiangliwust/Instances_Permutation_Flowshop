# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Nothing pending.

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
