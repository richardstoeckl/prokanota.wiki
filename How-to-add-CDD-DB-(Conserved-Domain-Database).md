# Overview

The CDD [(Conserved Domain Database)](https://www.ncbi.nlm.nih.gov/Structure/cdd/cdd_help.shtml#NCBI_curated_domains) is a complementary annotation resource from NCBI that identifies conserved protein domains. Unlike PGAP which uses HMM models for prokaryotic genome annotation, CDD provides broader domain classification useful for annotating protein families across all domains of life. This guide will walk you through downloading, processing, and configuring CDD for use with Prokanota.

## What We're Doing

Setting up CDD requires three distinct steps:

1. **Download and extract** the CDD database library file and associated metadata
2. **Prepare a mapping file** that tells Prokanota how to display CDD results
3. **Configure Prokanota's database settings** to use CDD for protein annotations

---

# 01. Downloading and Extracting the CDD Database

## Using bash

```bash
# Create a directory for CDD files
mkdir -p CDD
cd CDD

# Download the CDD database library (little-endian format for most systems)
curl -L -o Cdd_LE.tar.gz https://ftp.ncbi.nih.gov/pub/mmdb/cdd/little_endian/Cdd_LE.tar.gz

# Download the CDD identifier mapping table
curl -L -o cddid_all.tbl.gz https://ftp.ncbi.nih.gov/pub/mmdb/cdd/cddid_all.tbl.gz

# Download version information
curl -L -o cdd.info https://ftp.ncbi.nih.gov/pub/mmdb/cdd/cdd.info

# Extract the database archive
mkdir -p db
tar -xzf Cdd_LE.tar.gz -C db

# Decompress the mapping table
gunzip -c cddid_all.tbl.gz > cddid_all.tbl
```

## What Each Part Does

- `curl -L -o [filename] [URL]`
    - `curl`: Downloads files from the internet
    - `-L`: Follows redirects if NCBI's servers redirect the request
    - `-o`: Specifies the output filename

- The three downloads
    - **`Cdd_LE.tar.gz`**: The main CDD database library in "little-endian" format (compatible with most modern computers)
    - **`cddid_all.tbl.gz`**: A mapping table that links CDD identifiers to accession numbers, gene names, and descriptions
    - **`cdd.info`**: Version information about the database (useful for tracking which version you're using)

- `mkdir -p db`
    - Creates a subdirectory called `db` where the extracted database files will go
    - `-p`: Ensures the directory is created even if parent directories don't exist

- `tar -xzf Cdd_LE.tar.gz -C db`
    - `tar`: Extracts archive files
    - `-xzf`: Means "extract" (`x`), "gzip format" (`z`), "from file" (`f`)
    - `-C db`: Specifies the destination directory for extracted files

- `gunzip -c cddid_all.tbl.gz > cddid_all.tbl`
    - `gunzip`: Decompresses gzip files
    - `-c`: Writes decompressed output to standard output (rather than modifying the file in place)
    - `>`: Redirects the output to a new uncompressed file

## Running the Commands

- Open your terminal
- Navigate to your project directory: `cd /path/to/your/project`
- Copy and run the commands above
- Wait for downloads to complete (total file size is approximately 1.6 Gb, so this may take 5–15 minutes)
- You will see a progress bar for each download

## Verifying the Extraction

After extraction, verify that files were created successfully:

```bash
ls -lh                    # Shows all files in the CDD directory
ls -lh db/ | head -20     # Shows first 20 files in the extracted db directory
```

The `db/` directory should contain many files named things like `Cdd.00.rps` and other CDD database files. The `cddid_all.tbl` file should be 20-50 MB in size.

---

# 02. Preparing the CDD Mapping File

## What We're Doing

The `cddid_all.tbl` file contains metadata about each CDD domain, but its format doesn't exactly match what Prokanota expects. We need to:
- Read the mapping table
- Rename columns to standard names
- Create accession IDs in the format `CDD:[PSSM-ID]`
- Reorder columns to match Prokanota's requirements (accession, short_name, description, category)

## Using bash

```bash
# Download and process in one step
curl -s -L "https://ftp.ncbi.nih.gov/pub/mmdb/cdd/cddid_all.tbl.gz" | gunzip -c | awk -F'\t' '{print "CDD:"$1"\t"$2"\t"$3"\t"$1}' > CDD_mapping.tsv
```

## What Each Part Does

- `curl -s -L "https://ftp.ncbi.nih.gov/pub/mmdb/cdd/cddid_all.tbl.gz"`
    - Downloads the gzipped mapping table directly from NCBI
    - `-s`: Silent mode (suppresses progress bar and unnecessary output)

- `gunzip -c`
    - Decompresses the file on-the-fly without creating intermediate files

- `awk -F'\t' '{print "CDD:"$1"\t"$2"\t"$3"\t"$1}'`
    - Processes the decompressed data line by line
    - `-F'\t'`: Specifies that columns are separated by tabs
    - `"CDD:"$1`: Takes the first column (PSSM-ID) and prepends `CDD:` to create the accession identifier
    - `$2`: The second column (accession number)—used as short_name
    - `$3`: The third column (description)
    - `$1` (again): Uses PSSM-ID as the category field

- `> CDD_mapping.tsv`
    - Saves the reformatted output to a file named `CDD_mapping.tsv`

## Running the Command

- Open your terminal
- Navigate to your CDD directory: `cd /path/to/CDD`
- Paste the command and press Enter
- Wait for it to complete (usually takes 30 seconds to 2 minutes)
- Verify the result: `head CDD_mapping.tsv`

The output should show lines with four tab-separated columns: `CDD:[ID]`, accession, description, and PSSM-ID—with no header row.

---

# 03. Configuring Prokanota to Use CDD

## What We're Doing

Prokanota uses a configuration file called `databases.yaml` to specify which annotation databases are available and how to use them. We need to add a CDD section that tells Prokanota:
- Where to find the CDD database files
- Where to find the mapping file
- Which search tool to use (rpsblast—specialized for searching against conserved domain databases)
- What columns to include in the output
- What statistical thresholds to apply

## Adding to `databases.yaml`

Open your `databases.yaml` file and add the following configuration:

```yaml
  - name: cdd
    enabled: true
    order: 20
    search_tool: rpsblast
    db_path: "/path/to/cdd/db/Cdd"
    mapping_path: "/path/to/CDD_mapping.tsv"
    evalue_cutoff: 1.0e-3
    columns:
      - name: cdd_hit
        source: accession
      - name: cdd_short_name
        source: short_name
      - name: cdd_description
        source: description
      - name: cdd_category
        source: category
      - name: cdd_evalue
        source: evalue
```

## What Each Part Does

- `name: cdd`
    - The identifier for this database within Prokanota

- `enabled: true`
    - use this db for annotation

- `order: 20`
    - The priority order for running this database search (lower numbers run first)
    - Use a different number if you want CDD to run before or after other databases

- `search_tool: rpsblast`
    - Specifies to use rpsblast (Reverse Position-Specific BLAST), which is optimized for searching protein sequences against conserved domain databases

- `db_path` and `mapping_path`
    - Replace `/path/to/cdd/db` with the actual path to your extracted CDD database directory, plus the name of the Database (Usually "Cdd")
    - Replace `/path/to/CDD_mapping.tsv` with the actual path to your mapping file
    - These can be absolute paths (starting with `/`) or relative paths

- `evalue_cutoff: 1.0e-3`
    - Only report hits with an E-value below this threshold (0.001)
    - Lower E-values indicate stronger matches; you can adjust this depending on your sensitivity requirements

- `columns` section
    - Defines what information from CDD hits will be added to the output
    - Each column maps a display name to a source field from the mapping file

## Verifying the Configuration

After adding the configuration, you can verify it's correct:

```bash
# Check YAML syntax (if you have yamllint installed)
yamllint databases.yaml

# Or simply try to run Prokanota with CDD enabled—it will error if the paths are wrong
```

If the paths are incorrect, Prokanota will display an error message when you try to use CDD.

---

# Summary: CDD Database Is Ready

You've now prepared CDD for use with Prokanota:

1. **Database files**: Downloaded and extracted to `CDD/db/`
2. **Mapping file**: Created `CDD_mapping.tsv` with properly formatted metadata
3. **Configuration**: Added CDD to your `databases.yaml` file

To start using CDD annotations, simply set `enabled: true` in your `databases.yaml` file and run Prokanota. The pipeline will use rpsblast to search your protein sequences against the CDD conserved domain database and annotate any matches found above your E-value threshold.
