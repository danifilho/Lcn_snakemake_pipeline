# Lcn_snakemake_pipeline

1. Data directory structure
```text
Before executing the pipeline, set up the files as described below:

projeto/
├── Snakefile                 # Main pipeline file
├── config.yaml               # User-editable configuration file
├── 00_rawdata/               # Directory containing raw FASTQ files
│   ├── sample1_R1.fastq.gz
│   ├── sample1_R2.fastq.gz
│   ├── sample2_R1.fastq.gz
│   └── sample2_R2.fastq.gz
├── 01_cleandata/             # FASTQ files after cleaning (created automatically)
├── 02_alignment/             # SAM alignment files (created automatically)
├── 03_assembly/              # GTF assembly files (created automatically)
├── logs/                     # Log files for each rule
└── ref/                      # Reference files (genome, index, annotation)
    ├── TAIR10_index.1.ht2    # Example HISAT2 index files
    ├── TAIR10_index.2.ht2
    └── annotation.gtf
```

2. Detailed Explanation of the Snakefile

<p>The Snakefile is divided into four main parts: the configuration file declaration, the target rule (`all`), and three processing rules (`fastp`, `hisat2`, `stringtie`). Each block is explained in detail below.</p>

### 2.1 Loading the Configuration

```python
configfile: "config.yaml"
```

### 2.2 Target Rule: rule all

```python

rule all:
    input:
        expand("03_assembly/{sample}.gtf", sample=config["samples"])
```

<p>Purpose: In Snakemake, the rule named all is special: it defines the final files that the pipeline must produce. Snakemake automatically calculates the dependencies required to generate these files.

How it works: The expand() function creates a list of paths by replacing the {sample} placeholder with each sample name defined in config["samples"]. For example, if config["samples"] = ["sample1", "sample2"], the input of the all rule will be:</p>
```text
["03_assembly/sample1.gtf", "03_assembly/sample2.gtf"]

These files correspond to the final output of the transcript assembly.
```

### Rule 1: Preprocessing with fastp

```text
This rule implements Module 1 of Plant-LncPipe-v2: "Data preprocessing".

Relationship to the Original Pipeline

In Plant-LncPipe-v2, the preprocessing step uses fastp to:

- Remove sequencing adapters.

- Filter low-quality reads (based on Phred score).

- Remove reads that are too short.

- Generate quality reports in JSON and HTML formats.
```

#### Rule Structure
```python

rule fastp:
    input:
        r1 = "00_rawdata/{sample}_R1.fastq.gz",
        r2 = "00_rawdata/{sample}_R2.fastq.gz"
    output:
        r1_clean = "01_cleandata/{sample}_R1.clean.fastq.gz",
        r2_clean = "01_cleandata/{sample}_R2.clean.fastq.gz",
        json      = "01_cleandata/{sample}.fastp.json",
        html      = "01_cleandata/{sample}.fastp.html"
    log:
        "logs/fastp/{sample}.log"
    params:
        threads = config.get("fastp_threads", 4),
        extra = config.get("fastp_extra", "")
    threads: 4
    container:
        "docker://biocontainers/fastp:v0.23.4_cv1"
    shell:
        """
        fastp -i {input.r1} -I {input.r2} \
              -o {output.r1_clean} -O {output.r2_clean} \
              -j {output.json} -h {output.html} \
              -w {params.threads} \
              {params.extra} \
              > {log} 2>&1
        """
```

| Field  | Description |
| ------------- |:-------------:|
| input      | Input files: r1 and r2 are the raw paired-end FASTQ files located in 00_rawdata/. The {sample} pattern is replaced by the sample name during execution.     |
| output      | Generated files: two clean FASTQs (_R1.clean.fastq.gz and _R2.clean.fastq.gz) and two quality reports (fastp.json and fastp.html). All are saved in 01_cleandata/.     |
| log      | Log file to capture standard output and error from fastp    |
| params      | Dynamic parameters: threads obtained from config.yaml (default 4) and extra to pass additional arguments (e.g., --qualified_quality_phred 20).     |
| threads      | Number of threads Snakemake will allocate for this rule. Also used in the fastp -w command.     |
| container      | Docker image of fastp v0.23.4 automatically converted to Singularity. Snakemake downloads the image on first execution and reuses it.     |
| shell      | Command executed inside the container. Placeholders {input.r1}, {output.r1_clean}, etc., are replaced with actual paths. The redirection > {log} 2>&1 sends stdout and stderr to the log file.     |

#### Data Flow
<p>
- Input: Raw FASTQ of a sample.

- Output: Clean FASTQ + quality reports.

- Dependency: None, as raw data are provided by the user.</p>

### 2.4 Rule 2: Mapping with HISAT2


<p>- This rule is the first part of Module 2 of Plant-LncPipe-v2: "Transcriptome assembly".

- Relationship to the Original Pipeline

- In Plant-LncPipe-v2, alignment of clean reads against the reference genome is performed by HISAT2, a fast and sensitive aligner for RNA-Seq data. The --dta (downstream transcriptome assembly) parameter is used to generate alignments optimized for assembly with StringTie.<p> 

```python
rule hisat2:
    input:
        r1 = "01_cleandata/{sample}_R1.clean.fastq.gz",
        r2 = "01_cleandata/{sample}_R2.clean.fastq.gz",
        index = config["hisat2_index"]
    output:
        sam = "02_alignment/{sample}.sam"
    log:
        "logs/hisat2/{sample}.log"
    params:
        threads = config.get("hisat2_threads", 8),
        extra   = config.get("hisat2_extra", "--dta")
    threads: 8
    container:
        "docker://biocontainers/hisat2:v2.2.1.0-1-deb_cv1"
    shell:
        """
        hisat2 -x {input.index} \
               -1 {input.r1} -2 {input.r2} \
               -S {output.sam} \
               -p {threads} \
               {params.extra} \
               > {log} 2>&1
        """
```

| Field  | Description |
| ------------- |:-------------:|
| input      | Input files: r1 and r2 are the clean FASTQs generated by the fastp rule. index is the prefix of the HISAT2 index files (e.g., ref/TAIR10_index). Important: The index must be built beforehand.     |
| output      | SAM (Sequence Alignment/Map) file containing read alignments against the genome. Saved in 02_alignment/.     |
| log      | Log of the HISAT2 execution.    |
| params      | threads (default 8) and extra (default --dta, which is essential for assembly with StringTie). Can be overridden in config.yaml.     |
| threads      | 8 allocated threads.    |
| container      | Biocontainers image of HISAT2 v2.2.1.     |
| shell      | hisat2 command with options: -x (index), -1/-2 (paired reads), -S (SAM output), -p (threads), and extra parameters.     |

#### Data flow

<p>- Input: Clean FASTQs (from fastp rule) + genome index.

- Output: SAM file with alignments.

- Dependency: The hisat2 rule will only execute after the successful completion of the fastp rule for the same sample.<p>


