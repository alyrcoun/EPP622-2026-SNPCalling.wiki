# Lab Notebook Wiki - Test2 SNP Calling

Your Name: Alyssa Counce

Server: Sphinx

Repository URL: https://github.com/alyrcoun/EPP622-2026-SNPCalling/

## Setup

```bash
# Navigate to project directory
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622

# Create directory for test2.

```bash
mkdir test2
cd test2
```

## Objective
Running FastQC to assess quality of the raw data for samples A, B, C, D.

```bash
# Create directories for each analysis to keep raw data and separate analyses organized.
mkdir -p test2_analyses/fastqc_results \
         test2_analyses/fastp_results \
         test2_analyses/bwamem2_results \
         test2_analyses/bcftools_results \
         test2_analyses/eval 

# Navigate into FastQC direcory
cd test2_analyses/fastqc_results

# Symbolically link the raw FASTQ files. This saves disk space and prevents accidentally editing or deleting OG raw data.

nano link_data.sh

for file in /lustre/isaac24/proj/UTK0505/test2/reads/*fastq.gz
do
        echo $file
        ln -s $file .
done
```
Now run it and check if it worked.
```bash
bash link_data.sh
ls -la
```

## Step 1: Quality Control (FastQC + MultiQC)

### Commands

Make sure you have miniconda downloaded. 

```
conda activate snps
```
###FastQC

Fastqc lets us look at the quality of our reads.

```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/test2

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `_______`

One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | \- | \- | \- |
| B | \- | \- | \- |
| C | \- | \- | \- |
| D | \- | \- | \- |