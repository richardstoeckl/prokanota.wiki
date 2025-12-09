# Quick start

## Usage

Here is a rough overview:
1. Install [conda](https://docs.conda.io/en/latest/miniconda.html) (miniforge or miniconda is fine).
2. Install snakemake with:
```bash
conda install -c conda-forge -c bioconda snakemake
```
3. [Download the latest release from this repo](https://github.com/richardstoeckl/prokanota/releases/latest) and cd into it, or download the development version [directly from github](https://github.com/richardstoeckl/prokanota/archive/refs/heads/main.zip)
4. Edit the `config/config.yaml` to provide the paths to your results/logs directories, and the path to where you want the databases to be downloaded to.
5. Edit the `config/databases.yaml` to enable/disable databases or add custom ones.
6. Edit the `config/metadata.csv` file with the specific details for each assembly you want to annotate. Please note, that the sampleID you enter here will influence the naming of the contig and gene IDs!
7. Open a terminal in the main dir and start a dry-run of the pipeline with the following command. This will show you if you set up the paths correctly:

```bash
snakemake --sdm conda -n --cores
```
8. Run the pipeline with
```bash
snakemake --sdm conda --cores
```

## Adding a Custom Database (quick overview)

1. Prepare your database:
   - For HMM: Press your `.hmm` files using `hmmpress` or download ready-to-use ones
   - For RPS-BLAST: Build your database using `makeprofiledb` or download ready-to-use ones
2. Create a mapping file (TSV, no header): `accession<TAB>short_name<TAB>description<TAB>category`
3. Add an entry to `config/databases.yaml`:
   ```yaml
   databases:
     - name: MyCustomDB
       enabled: true
       order: 50
       search_tool: pyhmmer  # or rpsblast
       db_path: "/path/to/db.hmm"
       mapping_path: "/path/to/mapping.tsv"
       evalue_cutoff: 1.0e-3
       columns:
         - {name: MyDB_hit, source: query_name}
         - {name: MyDB_description, source: description}
         - {name: MyDB_evalue, source: evalue}
   ```
4. Run the pipeline—your custom database will be searched automatically