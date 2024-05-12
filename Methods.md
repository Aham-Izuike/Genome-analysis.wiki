### Workflow:

1. **Genome Assembly**
   1. Reads Quality Check (FastQC)
   2. Reads preprocessing: trimming (Trimmomatic)
   3. Reads Quality Check after trimming (FastQC)

1. **Genome Assembly** 
   1. Reads Quality Check (FastQC)
   2. Reads preprocessing: trimming (Trimmomatic)
   3. PacBio Genome assembly (Flye)
   4. Illumina and Nanopore Genome assembly (Spades)
   5. Assessing the quality of the Flye and SPades assemblies (MUMmerplot, Quast)
   6. Correct Flye assembly with Illumina short reads (BWA, Samtools, Pilon)
      - Align Illumina reads to Flye assembly(BWA)
      - Convert bwa output from SAM to BAM then sort and index the file (Samtools) 
      - Polish the Flye assembly with the indexed BAM files (Pilon)

2. Genome annotation 
     - Functional annotation (Prokka)

3. Comparative genomics
  3.1. Synteny comparison with a closely related genome, visualization (Blast, ACT)

4. Expression analysis
  4.1. Map RNA-Seq reads to the assembled genome (BWA)
  4.2. Count RNA reads (HTseq)
  4.3. Differential expression analysis (DESeq2)


1. **Pre-processing**: The raw reads from PacBio, Illumina, and nanopore will be put through the process of cleaning and trimming. FastQCT will be used in this step to attain quality metrics of the raw reads while Trimmomatic will be used for removal of low-quality reads, trimming, and removal of adaptors. (this step will be done for posterity's sake as the reads are already clean)
2. **De-novo Assembly**: As part of the whole genome sequencing (WGS) the Pacbio data will be assembled using Flye. Additionally, the Illumina and nanopore reads will be assembled using Spades for the long and short reads.
3. **Assembly evaluation:** During the evaluation, Quast will be used to retrieve some quality metrics such as GC content among others. 
4. **Synteny comparison:** As an extra step in validation Blast will be used to perform a synteny comparison. 
5. **Structural and functional annotation:** As the title suggests, structural and functional annotations will be made using Prokka.
6. **RNAseq alignment:** Here the RNA seq data is mapped to the assembled genome using BWA (Burrow Wheeler Aligner). The SAM/BAM files produced from this are processed with the help of SAMtools, which helps in indexing and sorting.
7. **Differential expression:** The aim here is to identify the genes whose expression levels show statistical significance for the improved fitness of  _Enterococcus faecium_ in serum. HTseq here is used to count the reads mapping to the genes in question. DESeq2 which is a differential expression analysis tool will also be used as an additional tool.
    
