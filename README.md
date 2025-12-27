# Gut Microbiome Signatures in Breast Cancer (PRJNA1356467)

This repository contains the bioinformatics pipeline used to analyze 16S rRNA amplicon sequencing data from an Indian cohort to identify microbial signatures associated with breast cancer.

## 📊 Project Overview
[cite_start]The primary goal is to determine if the gut microbiome composition of breast cancer patients is statistically distinct from healthy controls[cite: 6]. [cite_start]This analysis follows the requirements for the Bioinformatics Volunteer Challenge[cite: 1].

## 🛠Analysis Steps
The analysis was performed manually using **QIIME 2 (2024.2)** within a Conda environment. [cite_start]The workflow was optimized for memory efficiency (8GB RAM)[cite: 4, 14].

### 1. Data Acquisition
[cite_start]Raw FASTQ files were retrieved from NCBI BioProject PRJNA1356467[cite: 5, 10].

### 2. Denoising
[cite_start]Denoising was performed using DADA2 to generate an Amplicon Sequence Variant (ASV) table[cite: 17, 19].
```bash
qiime dada2 denoise-paired \
  --i-demultiplexed-seqs demux.qza \
  --p-trim-left-f 0 --p-trim-left-r 0 \
  --p-trunc-len-f 0 --p-trunc-len-r 0 \
  --o-table table.qza \
  --o-representative-sequences rep-seqs.qza \
  --o-denoising-stats stats.qza

### 3. taxonomy classification
qiime feature-classifier classify-consensus-vsearch \
  --i-query rep-seqs.qza \
  --i-reference-reads silva-138-99-seqs.qza \
  --i-reference-taxonomy silva-138-99-tax.qza \
  --p-maxaccepts 1 \
  --p-threads 1 \
  --o-classification taxonomy.qza
### 4. Diversity Analysis
# Generate tree for phylogenetic metrics
qiime phylogeny align-to-tree-mafft-fasttree \
  --i-sequences rep-seqs.qza \
  --o-rooted-tree rooted-tree.qza

# Calculate Core Metrics (Alpha and Beta)
qiime diversity core-metrics-phylogenetic \
  --i-phylogeny rooted-tree.qza \
  --i-table table.qza \
  --p-sampling-depth 10000 \
  --m-metadata-file metadata_final.tsv \
  --output-dir results/
