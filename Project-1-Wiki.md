### Project Plan

**Aim:**
In this project, I seek to reproduce the results of the following paper:
"RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium_ during growth in human serum” [(2017) by Xinglin Zhang et al.](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9).

In this paper, _Enterococcus faecium_ was studied. It is a gram-negative bacterium that occupies the human digestive system but also has a tendency to cause infections in the bloodstream among patients. One of the major aims of this project was to discern which genes enable the bacterium to survive in a relatively nutrient-deficient environment.

#### Steps and their analysis

1. **Pre-processing**: The raw reads from PacBio, Illumina, and nanopore will be put through the process of cleaning and trimming. FastQCT will be used in this step to attain quality metrics of the raw reads while Trimmomatic will be used for removal of low-quality reads, trimming, and removal of adaptors. (this step will be done for posterity's sake as the reads are already clean)
2. **De-novo Assembly**: As part of the whole genome sequencing (WGS) the Pacbio data will be assembled using Flye. Additionally, the Illumina and nanopore reads will be assembled using Spades for the long and short reads.
3. **Assembly evaluation:** During the evaluation, Quast will be used to retrieve some quality metrics such as GC content among others. 
4. **Synteny comparison:** As an extra step in validation Blast will be used to perform a synteny comparison. 
5. **Structural and functional annotation:** As the title suggests, structural and functional annotations will be made using Prokka.
6. **RNAseq alignment:** Here the RNA seq data is mapped to the assembled genome using BWA (Burrow Wheeler Aligner). The SAM/BAM files produced from this are processed with the help of SAMtools, which helps in indexing and sorting.
7. **Differential expression:** The aim here is to identify the genes whose expression levels show statistical significance for the improved fitness of  _Enterococcus faecium_ in serum. HTseq here is used to count the reads mapping to the genes in question. DESeq2 which is a differential expression analysis tool will also be used as an additional tool.
    
#### Additional analysis

1. **Plasmid Identification:** After assembly, the plasmids will be identified using tools that specialize in recognizing plasmids some example of tools are MOB-suite, PlasmidFinder, or PlasFlow.



## timeline

| Analysis                | Tool(s)                 | Processing time | Output Files | Due date   |
| :---------------------- | ----------------------- | --------------- | ------------ | ---------- |
| Pre-processing          | FastQC, <br>Trimmomatic | 10-50 mins      | FASTQ        | 11th april |
| De-Novo Assembly        | Flye, Spades            | 2 hours         | FASTA        | 11th april |
| Assembly evaluation     | Quast, <br>BCF          | 15-90 mins      | TXT, HTML    | 11th april |
| Synteny comparison      | Blast                   | 1-2 hours       | XML, HTML    | 20th april |
| Annotation              | Prokka                  | 5 mins          | GFF3, TXT    | 20th april |
| RNAseq alignment        | BWA                     | 2 hours         | SAM          | 20th april |
| Assembly polishing      | Pilon                   | 5 hours         | FASTA        | 10th may   |
| Differential expression | HTseq, <br>DEseq2       | 8 hours         | CSV, Excel   | 10th may   |
| Visualization           | IGV                     | 2 hours         | GFF          | 10th may   |
| Additional analysis     | NAN                     | NAN             | NAN          | 14th may   |



## Project management
Below is the structure of the repositories data management.

![Mind Maps](https://github.com/Aham-Izuike/Genome-analysis/assets/165133759/c5ff367f-1e78-49fa-80c8-8dbab9204ee7)
