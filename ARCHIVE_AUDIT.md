# Historical archive audit

[Overview](README.md) · [Software references](SOFTWARE_REFERENCES.md)

Snapshot: 12 December 2026, based on the complete recursive Git tree at commit 9cc5c292e3773a7abf7e1071191ab6e4e5d4e39c. The listing contains 22,046 entries (files and directories). Counts below describe retained records, not validated biological results.

## Genome inventories

| Dataset | Accession entries | Unique identifiers | Tracked files in dataset |
| --- | ---: | ---: | ---: |
| all-xc | 447 | 446 | 22 |
| xcc | 338 | 338 | 17722 |
| misc-strains | 72 | 72 | 881 |
| xc-unknown | 53 | 53 | 685 |
| xcr-xci | 53 | 52 | 641 |

Counts are from whitespace-separated tokens in each historical accession list. Two lists contain repeated identifiers. Dataset overlap has not been resolved; do not add counts to estimate a unique study cohort. Historical lists remain unchanged.

## Evidence status

All five datasets retain a FastTree Newick output and historical PhaME configuration/command records. Four specialist packages have retained annotation outputs somewhere in the archive. The other four are represented by command records without retained analytical outputs. File counts are not counts of predictions, successful runs or unique genomes.

| Historical software | Evidence in archive |
| --- | --- |
| Phigaro | Retained BED, GFF3, TSV and HTML records |
| geNomad | Retained logs and structured intermediate/output records |
| DefenseFinder | Retained historical annotation tables |
| PADLOC | Retained historical annotation tables |
| PhageBoost | Command record; installation errors recorded |
| DeepVirFinder | Command record; completion unverified |
| PhiSpy | Installation record; no analysis invocation documented |
| VirFinder | Installation and commented examples; execution unverified |

Absence of tracked outputs does not prove that no local analysis occurred. Presence of an output does not demonstrate valid completion or biological activity. The recursive inventory was inspected at filename level; individual prediction rows and all logs were not independently validated in this pass.

## Interpretation limits

Historical dataset labels need taxonomic and accession provenance review. Database versions and software environments may differ. Predictions are computational annotations, not experimental evidence of infectivity, susceptibility, defence activity or host range. Missing or empty outputs cannot automatically be interpreted as biological absence.
