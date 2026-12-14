# Comparative survey of phage-associated sequences in *Xanthomonas*

This research archive examines bacterial evolutionary relationships and computational annotations of phage-associated sequences and antiviral systems in historical genome collections, with particular emphasis on *Xanthomonas campestris* (Xc) and *Xanthomonas campestris* pv. *campestris* (Xcc).

## Project at a glance

Five historical comparative datasets retain bacterial phylogenomic trees. Four specialist annotation packages have archived outputs; four others have only exploratory command or installation records. The scientific rationale for these complementary categories is to place computational genomic observations in evolutionary context and distinguish different types of annotation. This is an inferred rationale, not a recorded experimental design.

![Historical accession inventories](docs/figures/dataset-scope.svg)

*Figure 1. Unique accession identifiers within each historical list. Lists overlap and must not be summed as a unique cohort.*

| Dataset | Historical scope | Accession entries | Unique within list |
| --- | --- | ---: | ---: |
| [all-xc](all-xc/) | Broad *X. campestris* comparison | 447 | 446 |
| [xcc](xcc/) | *X. campestris* pv. *campestris* | 338 | 338 |
| [misc-strains](misc-strains/) | Additional strains | 72 | 72 |
| [xc-unknown](xc-unknown/) | *X. campestris* records with unresolved designation | 53 | 53 |
| [xcr-xci](xcr-xci/) | Historical Xcr/Xci comparison | 53 | 52 |

Dataset names describe historical scope, not independently verified taxonomic assignments. Repeated accession entries and overlapping membership are discussed in the [archive audit](ARCHIVE_AUDIT.md).

## Software and scientific purpose

| Software | What it achieves | Inferred scientific rationale | Evidence |
| --- | --- | --- | --- |
| PhaME ([Shakya et al., 2020](https://doi.org/10.1038/s41598-020-58356-1)) | Whole-genome comparative phylogenetics | Establish bacterial evolutionary context | Trees retained |
| FastTree 2 ([Price et al., 2010](https://doi.org/10.1371/journal.pone.0009490)) | Approximate maximum-likelihood tree inference | Represent relationships in large genome collections | Trees retained |
| Phigaro ([Starikova et al., 2020](https://doi.org/10.1093/bioinformatics/btaa250)) | Computational prophage annotation | Describe phage-associated genomic variation | Annotation records retained |
| geNomad ([Camargo et al., 2024](https://doi.org/10.1038/s41587-023-01953-y)) | Viral and plasmid sequence classification and annotation | Broader mobile-element context | Annotation records retained |
| DefenseFinder ([Tesson et al., 2022](https://doi.org/10.1038/s41467-022-30269-9)) | Computational annotation of bacterial antiviral systems | Context for bacterial genome evolution | Annotation records retained |
| PADLOC ([Payne et al., 2021](https://doi.org/10.1093/nar/gkab883)) | Computational annotation of antiviral systems | Complementary historical annotation context | Annotation records retained |

### Exploratory software records

| Software | General purpose | Recorded status |
| --- | --- | --- |
| PhageBoost ([2021 publication](https://doi.org/10.1093/nargab/lqaa109)) | Machine-learning-based prophage annotation | Installation errors |
| DeepVirFinder ([Ren et al., 2020](https://doi.org/10.1007/s40484-019-0187-4)) | Viral sequence classification | Commands only; completion unverified |
| PhiSpy ([Akhter et al., 2012](https://doi.org/10.1093/nar/gks406)) | Prophage prediction | Installation only |
| VirFinder ([Ren et al., 2017](https://doi.org/10.1186/s40168-017-0283-5)) | Viral sequence classification | Installation and illustrative commands |

These exploratory tools represent alternative computational approaches considered during the project, not demonstrated completed methods. See [full software bibliography](SOFTWARE_REFERENCES.md).

## Retained evidence and related study

The [archive audit](ARCHIVE_AUDIT.md) provides dated inventory counts and evidence limitations. The archive retains five bacterial phylogenomic trees and extensive annotation records. File counts are not biological findings; prediction totals and individual run completion have not been validated.

A separate historical *X. oryzae* investigation reports 41 sampled genomes and 142 candidate prophages. See the [related study summary](RELATED_ORYZAE_STUDY.md), including aggregate sampling figure and statistical caveats. Its findings are distinct from this survey.

## Research documentation

- [Archive audit and summary tables](ARCHIVE_AUDIT.md)
- [Software references and scientific context](SOFTWARE_REFERENCES.md)
- [Research roadmap](RESEARCH_ROADMAP.md)
- [Research handover](RESEARCH_HANDOVER.md)

Computational predictions are not experimental evidence of infectivity, host range, susceptibility or biological function. Historical software and database versions and dataset scope require review before scientific comparisons. 

## Related research

- [Central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes)
- [NCPPB *Xanthomonas* genome reassessment](https://github.com/davidjstudholme/ncppb-xanthomonas)

These are complementary resources, not evidence that identical assemblies were used.

---

[David J. Studholme](https://github.com/davidjstudholme) · [Research catalogue](https://github.com/davidjstudholme/davidjstudholme/blob/main/RESEARCH_CATALOGUE.md)
