# 🧬 SARS-CoV-2 Spike Gene Mutation Aligner

An automated bioinformatics pipeline developed in Python to perform global sequence alignment and detect point mutations, insertions, and deletions in viral genomes. 

This project specifically analyzes the evolutionary divergence of the **SARS-CoV-2 Omicron Variant (BA.1)** compared to the original **Wuhan-Hu-1 Reference Strain**, focusing specifically on the Spike (S) Glycoprotein gene.

## 🎯 Objective
To build a computationally efficient "dry lab" tool capable of reading raw genomic data (FASTA), performing Needleman-Wunsch dynamic programming alignment, and outputting biologically relevant mutation statistics using custom indexing algorithms.

## 🛠️ Technology Stack
* **Language:** Python 3.10
* **Environment:** Jupyter Notebooks / Miniconda (macOS)
* **Core Libraries:** 
  * `Biopython` (`SeqIO`, `PairwiseAligner`) for sequence parsing and global alignment.
  * `Matplotlib` for data visualization.

## 🔬 Methodology & Pipeline Architecture

1. **Data Acquisition & Extraction:**
   * Raw FASTA files downloaded from NCBI Nucleotide Database.
   * Reference Strain: `NC_045512.2`
   * Omicron Variant: `OM287553.1`
   * *Optimization:* The sequences are sliced to strictly isolate the Spike Gene region (including a safety buffer) to reduce dimensionality and drastically improve alignment execution time.

2. **Global Pairwise Alignment Engine:**
   * Utilized Biopython's `PairwiseAligner`.
   * **Scoring Parameters:** Configured with a strict gap penalty system (Open: -5, Extend: -1) to accurately reflect biological reality and prevent algorithmic "over-gapping".

3. **Custom Mutation Scanner (The Core Algorithm):**
   * Designed an iterative scanner that traverses the synchronized aligned strings via coordinate indexing (`range(len(aligned_seq))`).
   * Implemented mutually exclusive conditional logic to classify sequence variations into three distinct biological events:
     * **Substitutions:** Mismatched base pairs (excluding gaps).
     * **Deletions:** Presence of a nucleotide in the Reference, but a gap (`-`) in the Variant.
     * **Insertions:** Presence of a gap (`-`) in the Reference, but a nucleotide in the Variant.

4. **Data Visualization:**
   * Automated generation of a Matplotlib Bar Chart to visually quantify the mutational load.

## 📊 Results

The scanner successfully identified the hallmark mutational profile of the Omicron (BA.1) Spike Gene:
* **~30 Point Mutations (Substitutions)**
* **High incidence of Indels (Insertions/Deletions)**

*(Note: Exact numbers may vary slightly depending on the specific buffer limits applied during the slicing phase).*