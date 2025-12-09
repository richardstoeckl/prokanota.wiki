# About

Prokaryotic genome annotation is a complex, multi-faceted task. Excellent tools like [Prokka](https://github.com/tseemann/prokka) and [Bakta](https://github.com/oschwengers/bakta) provide streamlined, user-friendly annotation that works well for most bacterial genomes. However, their hierarchical annotation systems can lose important nuances, and they often struggle with non-standard organisms—particularly archaeal species—where database coverage is more limited.

On the other end of the spectrum, sophisticated custom annotation pipelines like those described by [Dombrowski, Nina, et al. Nature Communications, vol. 11, no. 1, Aug. 2020, p. 3939](https://doi.org/10.1038/s41467-020-17408-w) provide exceptional flexibility and depth, but require substantial bioinformatics expertise and manual configuration.

**Prokanota fills the gap between these approaches.** It provides:

- **An efficient, well-tested backbone** that handles gene prediction and feature annotation automatically
- **Detailed documentation** (in the wiki) and helper scripts to facilitate database setup
- **A modular, config-driven database system** that allows users to customize their annotations without writing code
- **Multi-database top-hit reporting** that preserves annotation nuances and allows informed manual curation

This design philosophy means you can start with the well documented databases like ([CDD](https://www.ncbi.nlm.nih.gov/Structure/cdd/cdd_help.shtml#NCBI_curated_domains), [COG](https://www.ncbi.nlm.nih.gov/COG/), [arCOG](https://pubmed.ncbi.nlm.nih.gov/25764277/), [PGAP](https://ftp.ncbi.nlm.nih.gov/hmm/)) and gradually add custom HMM or RPS-BLAST databases as your annotation needs evolve—no Snakemake expertise required.