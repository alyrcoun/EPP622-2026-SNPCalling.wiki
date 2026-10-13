# Lab Notebook Wiki - Template for Test2 SNP Calling

**Instructions:**Copy each the template to your own github wiki. You are welcome to break into multiple pages if that makes it easier for you, just keep all the sections.

**Every command must be copy-pasteable and complete.** Not `ran fastp on the samples`. The actual command, with the actual arguments, in a formatted code block.

**Each command needs a comment.** What are you running and why? No need to be too long, but something like "Running FastQC to check the quality of the reads."

Your Name: Alyssa Counce

Server: Sphinx

Repository URL: https://github.com/alyrcoun/EPP622-2026-SNPCalling/

## Setup

Create directory.

```bash
mkdir test2
cd test2
```

Symbolically link provided files.

```bash
nano link_data.sh

for file in /lustre/isaac24/proj/UTK0505/test2/ref/*fastq.gz
do
        echo $file
        ln -s $file .
done
```
Now run it.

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