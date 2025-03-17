[![Snakemake](https://img.shields.io/badge/snakemake-7.32.4-brightgreen.svg)](https://snakemake.github.io)
[![Python](https://img.shields.io/badge/python-3.8.20-blue.svg)](https://www.python.org)
[![Platforms](https://img.shields.io/badge/platform-linux--64-lightgrey)](https://github.com/moiexpositoalonsolab/Quantas/releases)

# Quantas2.0

*Wang Ye edited on Mar 17, 2025*

# Getting Started
-------------------
Simply download the whole Quantas2.0 folder to somewhere. No installation is needed - just extract the files to somewhere.

You will furthermore need one of conda / miniconda / anaconda.

First, install conda locally or on your cluster. Then, use that to install and activate the snackm environment, from within the main Quantas2.0 directory:


# Preparing the environment

Snakemake, conda, python, pandas, and numpy are notorious for causing trouble when mixing their versions. We make sure to always use the same versions of these tools by running the main pipeline in an environment of its own, instead of using your local versions of the tools.

```bash
# Create and activate a conda environment for running snakemake.
cd /path/to/Quantas2.0
conda create --name snackm python=3.8
conda activate snackm
```

```bash
#Example of install STAR for reads mapping
conda install -c bioconda star 
```

# Example dataset

```bash
# Prepare the config.yaml 
fastq_dir: "/example" 
genome_dir: "/example" #genomefile file directory
output_dir_mapping: "results/step1_mapping" #Default output directory
```
The config/config.yaml was copied to the example directory, and adjusts the paths in the  config.yaml are needed. All other settings are left at their defaults.

Note that we are using Human hg19 as a  exemplary genome here.


# Run the pipeline
For example, calculating the splicing site usage(SSU) from FASTQ file:
```bash
#--rerun-incomplete, add this parameter if you rerun the pipeline
snakemake -s ./example/Quantas_SSU.smk -j 16 #use 16 CPU cores
```

# Results
The output directory of all analysis steps are under `./results`. In the `results` folder, the default output directory from step1 to step5 are `step1_mapping`,`step2_bedfiles`,`step3_mapping_stats`,`step4_splice_usage`, `step5_expression_matrix`,respectively.

Note that all the output direcotry settings could be costumized by changing the parameters in `config.yaml`.

# Issues
For **questions, bug reports, and feature requests**,
[open an issue](https://github.com/yw4291/Quantas2.0/issues).


