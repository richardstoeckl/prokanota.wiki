# How to add the HMM database of the PGAP [(Prokaryotic Genome Annotation Pipeline)](https://github.com/ncbi/pgap)

## Overview

This tutorial will guide you through converting NCBI's PGAP [(Prokaryotic Genome Annotation Pipeline)](https://github.com/ncbi/pgap) HMM data to use with Prokanota.
First you will need to create a mapping file, and you will need to download and process the actual HMM files themselves.
We'll do this using simple bash commands.

## Preparing the mapping file
### What We're Doing

We're downloading a database file from NCBI, extracting the columns we need, and reformatting them into the structure Prokanota expects. The final file will be "tab separated" and have 4 columns (with no header):
- Accession ID
- Gene symbol (short name)
- HMM name (description)
- Category (can be anything, but for this we will fix as "NA")

Here it's shown using bash commands, but this could be replicated in Excel or LibreOffice or R or Python or whatever you are comfortable with.

---

### Using bash

```bash
# Step 1: Download the file
curl -s "https://ftp.ncbi.nlm.nih.gov/hmm/18.0/hmm_PGAP.tsv" > hmm_PGAP_raw.tsv

# Step 2: Remove the header and extract columns, then add the NA column
tail -n +2 hmm_PGAP_raw.tsv | cut -f1,2,3 | awk -F'\t' '{print $0"\tNA"}' > PGAP_mapping.tsv

# Optional: Clean up the temporary file
rm hmm_PGAP_raw.tsv
```

### What Each Part Does

-  `curl -s "https://ftp.ncbi.nlm.nih.gov/hmm/18.0/hmm_PGAP.tsv"`
    - `curl`: A tool that downloads files from the internet
    - `-s`: Silent mode—shows only errors, not progress information
    - URL: The exact location of the NCBI PGAP database file, specifically to version 18.0. If a newer version is available, you can check the NCBI FTP directory and update the version number accordingly

- `tail -n +2`
    - **`tail`**: Shows the end of a file (or with `-n +2`, shows from line 2 onward)
    - This effectively removes the header row

- `cut -f1,2,3`
    - **`cut`**: Extracts specific columns
    - **`-f1,2,3`**: Means "fields (columns) 1, 2, and 3"

- `awk -F'\t' '{print $0"\tNA"}'`
    - **`$0`**: Refers to the entire line (the 3 columns we just extracted)
    - **`"\tNA"`**: Appends a tab and "NA" to the end

- `> PGAP_mapping.tsv`
    - `>`: Redirects the output to a file instead of displaying it on screen
    - `PGAP_mapping.tsv`: The name of the file created in your current directory

### Running the Command
- Open your terminal
- Navigate to where you want to save the file: `cd /path/to/your/project`
- Paste the command and press Enter
- Wait for it to complete (usually takes 10-30 seconds)
- Check the result: `head PGAP_mapping.tsv` (shows first 10 lines without a header)

The output should show lines of accession IDs, gene symbols, descriptions, and "NA" values—all separated by tabs with no header row.

## Preparing the database

### What We're Doing

The mapping file tells Prokanota what each HMM is called and what it does, but we also need the actual HMM data itself. This comes from NCBI as a single compiled library file (`.LIB` format), which contains all the Hidden Markov Models that PGAP uses to identify and annotate protein sequences.

We'll download this database file from NCBI's FTP server. The file is relatively large (approximately 2.5 Gb depending on the version), so it may take a minute or two to download depending on your internet connection.

### Using bash

```bash
curl -L -o PGAP_database.LIB https://ftp.ncbi.nlm.nih.gov/hmm/18.0/hmm_PGAP.LIB
```

### What Each Part Does

- `curl -L`
    - `curl`: A tool that downloads files from the internet
    - `-L`: Follows redirects if the server redirects the request to a different location (NCBI's servers sometimes do this)

- `-o PGAP_database.LIB`
    - `-o`: Specifies the output filename
    - `PGAP_database.LIB`: The name of the file to save on your computer (you can change this to whatever you prefer)

- URL: `https://ftp.ncbi.nlm.nih.gov/hmm/18.0/hmm_PGAP.LIB`
    - Points to NCBI's FTP server and specifically to version 18.0 of the PGAP HMM library
    - If a newer version is available, you can check the NCBI FTP directory and update the version number accordingly

### Running the Command

- Open your terminal
- Navigate to where you want to save the database file: `cd /path/to/your/project`
- Paste the command and press Enter
- Wait for it to complete (this may take 1–5 minutes depending on your internet speed)
- You will see a progress bar showing the download percentage

### Verifying the Download

After the download completes, verify that the file was created successfully:

```bash
ls -lh PGAP_database.LIB
```

This command displays the file size and creation date. The file should be at least 2 Gb in size. If the file is only a few bytes or shows an error, the download may have failed—try running the curl command again.

You can also check the file integrity:

```bash
file PGAP_database.LIB
```

The output should indicate it's a binary file, confirming the database downloaded correctly.

---

## Summary: You Now Have Everything You Need

You've now prepared both components required to use PGAP HMM data with Prokanota:

1. **`PGAP_mapping.tsv`**: The metadata file that tells Prokanota what each HMM is called and what it annotates
2. **`PGAP_database.LIB`**: The actual HMM library file containing all the sequence models used for annotation

Now you can add and enable the database search in Prokanota by adding it to the `databases.yaml` file for example like this:

```{.databases.yaml}
databases:
  - name: pgap
    enabled: true
    order: 10
    search_tool: pyhmmer
    db_path: "/path/to/PGAP_database.LIB"
    mapping_path: "/path/to/PGAP_mapping.tsv"
    evalue_cutoff: 1.0e-3
    columns:
      - name: pgap_hit
        source: query_name
      - name: pgap_short_name
        source: short_name
      - name: pgap_description
        source: description
      - name: pgap_category
        source: category
      - name: pgap_evalue
        source: evalue
```

