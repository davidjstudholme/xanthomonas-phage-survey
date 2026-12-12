# Related Xanthomonas oryzae study

[Overview](README.md) · [Roadmap](RESEARCH_ROADMAP.md)

A related research essay, *To what extent are phage integration sites constrained by genomic context in Xanthomonas oryzae?*, reports a separate historical computational investigation. Its findings are not results of the five archived datasets in this repository.

## Reported study scope

| Statistic | Reported count |
| --- | ---: |
| Eligible genomes | 71 |
| Initially selected | 50 |
| Final sample | 41 |
| Major bacterial clades | 2 |
| Candidate prophages | 142 |
| Candidates selected for further classification (abstract) | 95 |
| Genomes with an extrachromosomal element | 5 |

![Historical sample accounting](docs/figures/oryzae-sample-accounting.svg)

**Figure 1.** Original summary of historical sampling counts, based on the essay's Figure 1 and Supplementary Table 1. These are study selection counts, not a prevalence estimate.

The essay describes computational annotations and reports a departure from a simple random-distribution model (variance-to-mean ratio 1.52). This is a historical reported observation, not a newly verified result. Most candidate viral annotations were assigned unknown taxonomy. The essay explicitly notes changes in viral nomenclature.

## Software context

The essay identifies Proksee as its visualization environment and Phigaro 1.0.1 as its historical annotation tool. It cites Grant et al. (2023), Proksee, and Starikova et al. (2020), Phigaro. These are distinct records from the software versions in the present repository. The essay describes plotting with Python/matplotlib and historical phylogenetic visualization. No executable code is embedded in the supplied Word document; it refers to separately hosted resources. Their availability, licensing and relationship to the present archive were not verified.

## Scientific caveats

- The abstract reports 95 selected candidates whereas Supplementary Table 7 totals 96 observations. The counting units require reconciliation.
- The sample was selected rather than population-representative.
- The essay acknowledges limited statistical power and multiple testing. Supplementary Table 5 also contains very small expected frequencies, limiting the interpretation of the reported asymptotic chi-squared test.
- Shared evolutionary history and nonindependence of observations complicate interpretation of genomic associations.
- Computational annotations do not establish biological activity, causation or functional consequences.

The supplied essay contains four embedded figures: sampling flowchart, coordinate-distribution plots, a phylogenetic annotation matrix and a historical taxonomy chart. Only the aggregate sampling figure has been redrawn here. The original essay and artwork are not republished, and no code or detailed locus-level results have been copied. This note is a contextual record, not a validated extension of the main survey.
