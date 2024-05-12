# Workflow:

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

2. **Genome Annotation** 
   1. Functional annotation (Prokka)

3. **Comparative Genomics**
   1. Synteny comparison with a closely related genome, visualization (Blast, ACT)

4. **Differential Expression Analysis**
   1. Mapping the RNA-Seq reads to the polished Flye assembly (BWA)
   2. Counting the RNA reads (HTseq)
   3. Differential expression analysis (DESeq2, R)

## Quality control procedure and outputs:

To perform quality checks on the raw reads from High-throughput sequencing.
Full slurm codes can be found [here](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/FastQC_PreDeNovoAssembly_29thMarch.sh).

`fastqc -o /home/izuike/project_1/Genome-analysis/analysis/quality_control /home/izuike/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz
fastqc -o /home/izuike/project_1/Genome-analysis/analysis/quality_control /home/izuike/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz`


## Basic Statistics

| Measure                            | Value                                  |
|------------------------------------|----------------------------------------|
| Filename                           | E745-1.L500_SZAXPI015146-56_1_clean.fq.gz |
| File type                          | Conventional base calls                |
| Encoding                           | Illumina 1.5                           |
| Total Sequences                    | 1666667                                |
| Sequences flagged as poor quality  | 0                                      |
| Sequence length                    | 90                                     |
| %GC                                | 37                                     |

The Basic statistics suggest that there are no poor sequences flagged and that the GC content is 37% which is a fairly good percentage.
According to the United States government, Department of Justice "Primers with a 40-60% GC content ensure stable binding of primer/template."


## Per base sequence quality
![Per base quality 1](https://github.com/Aham-Izuike/Genome-analysis/assets/165133759/3c432ce2-2272-42d3-9522-186b96869448)

![Per base quality 2](https://github.com/Aham-Izuike/Genome-analysis/assets/165133759/93aa34ac-6612-4a58-9ef1-3258610e09e7)

## Per sequence quality scores
![Per sequnce quality 1](https://github.com/Aham-Izuike/Genome-analysis/assets/165133759/fbf902d3-0094-45f8-8639-530e5e412213)

## Per sequence GC content
![Per sequence Gc content 1](https://github.com/Aham-Izuike/Genome-analysis/assets/165133759/56226466-e62e-4faf-be03-eb1b2fddb6b2)




    
