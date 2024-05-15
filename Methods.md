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
Full slurm codes can be found in the highlighted "code snippet" tags.<br>

[code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/FastQC_PreDeNovoAssembly_29thMarch.sh): <br>
`fastqc -o /home/izuike/project_1/Genome-analysis/analysis/quality_control /home/izuike/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz <br>
fastqc -o /home/izuike/project_1/Genome-analysis/analysis/quality_control /home/izuike/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz`<br>

Among the output files is an HTML file that shows the basic statistics among others such as sequence quality, GC content and quality scores.<br>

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


## Trimming of reads

Despite having good quality reads, Trimmomatic was run to ensure adaptors were removed and to improve the overall quality of the reads. <br>
[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/Trimmomatic_29thMarch.sh):<br>
`java -jar $TRIMMOMATIC_ROOT/trimmomatic.jar PE -threads 2 E745-1.L500_SZAXPI015146-56_1_clean.fq.gz \<br>
E745-1.L500_SZAXPI015146-56_2_clean.fq.gz /home/izuike/output/misc/E745-1.L500_SZAXPI015146-56_1_clean_paired.fq.gz /home/izuike/output/misc/E745-1.L500_SZAXPI015146-56_1_clean_unpaired.fq.gz \<br>
/home/izuike/output/misc/E745-1.L500_SZAXPI015146-56_2_clean_paired.fq.gz \<br>
/home/izuike/output/misc/E745-1.L500_SZAXPI015146-56_2_clean_unpaired.fq.gz TRAILING:28 MINLEN:75`<br>

**Arguments**<br>
TRAILING:28: Cuts bases off the end of a read, if below a threshold quality of 28.<br>
MINLEN:75: Drops the read if it is below a length of 75.<br>
-threads 2: Indicates that 2 threads should be used. <br>
PE: indicates that paired-end reads are being used as opposed to single-end (SE).<br>

## Assembly and Evaluation

### Pacbio reads (Flye):
[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/flye_assembly_1stApril.sh):
`flye --pacbio-raw /crex/proj/uppmax2024-2-7/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/m13102* --out-dir /home/izuike/output/flye_files/out_pacbio --genome-size 3m --threads 2`

**Arguments**<br>
--pacbio-raw: Indicates that the assembler is being fed raw Pacbio reads.<br>
--genome-size 3m: indicates the size of the genome which is set to 3 million. (In hindsight should probably have been set to 2 million considering the FastQC results).<br>
--threads 2: Indicates that 2 threads should be used.<br>

**Pacbio evaluation (Quast)**<br>
[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/quast_flye_Assembly.sh):<br>
`quast.py -o /home/izuike/output/flye_files/pacbio_eval /home/izuike/output/flye_files/out_pacbio/assembly.fasta`

Results:
| Statistics without reference     | Assembly |
|----------------------------------|----------|
| # contigs                        | 12       |
| # contigs (>= 0 bp)              | 12       |
| # contigs (>= 1000 bp)           | 12       |
| # contigs (>= 5000 bp)           | 10       |
| # contigs (>= 10000 bp)          | 10       |
| # contigs (>= 25000 bp)          | 7        |
| # contigs (>= 50000 bp)          | 4        |
| Largest contig                   | 1,414,511|
| Total length                     | 3,192,055|
| Total length (>= 0 bp)           | 3,192,055|
| Total length (>= 1000 bp)        | 3,192,055|
| Total length (>= 5000 bp)        | 3,185,653|
| Total length (>= 10000 bp)       | 3,185,653|
| Total length (>= 25000 bp)       | 3,141,733|
| Total length (>= 50000 bp)       | 3,043,836|
| N50                              | 1,362,695|
| N75                              | 1,362,695|
| L50                              | 2        |
| L75                              | 2        |
| GC (%)                           | 37.71    |

Below are the output files: <br>
[HTML output](https://github.com/Aham-Izuike/Genome-analysis/blob/main/analysis/4_flye_assembly_evaluation/report.html)
[TXT output](https://github.com/Aham-Izuike/Genome-analysis/blob/main/analysis/4_flye_assembly_evaluation/report.txt)

### Illumina and Nanopore reads (SPades):
As a secondary analysis SPades was used to assemble the Illumina and Nanopore reads.<br>
[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/quast_spades_assembly.sh): <br>
`quast.py -o /home/izuike/output/spades_files/spades_eval /home/izuike/output/spades_files/scaffolds.fasta`

**Illumina and Nanopore evaluation (Quast)**<br>
[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/quast_spades_assembly.sh):<br>
`quast.py -o /home/izuike/output/spades_files/spades_eval /home/izuike/output/spades_files/scaffolds.fasta`


Result:
| Statistics without reference  | Assembly |
|-------------------------------|----------|
| # contigs                     | 19       |
| # contigs (>= 0 bp)           | 69       |
| # contigs (>= 1000 bp)        | 18       |
| # contigs (>= 5000 bp)        | 16       |
| # contigs (>= 10000 bp)       | 14       |
| # contigs (>= 25000 bp)       | 13       |
| # contigs (>= 50000 bp)       | 10       |
| Largest contig                | 711,421  |
| Total length                  | 3,111,645|
| Total length (>= 0 bp)        | 3,120,697|
| Total length (>= 1000 bp)     | 3,111,126|
| Total length (>= 5000 bp)     | 3,104,566|
| Total length (>= 10000 bp)    | 3,089,939|
| Total length (>= 25000 bp)    | 3,077,556|
| Total length (>= 50000 bp)    | 2,985,873|
| N50                           | 485,854  |
| N75                           | 204,006  |
| L50                           | 3        |
| L75                           | 6        |
| GC (%)                        | 37.65    |
| # N's                         | 861      |
| # N's per 100 kbp             | 27.67    |

Below are the output files: <br>
[HTML output](https://github.com/Aham-Izuike/Genome-analysis/blob/main/analysis/5_spades_assembly_evaluation/report.html)
[TXT output](https://github.com/Aham-Izuike/Genome-analysis/blob/main/analysis/5_spades_assembly_evaluation/report.txt)
<br>
## Further improvement of the Assembly

Considering that both assemblies were pretty decent but that the Flye assembly overall had slightly better results in the quast analysis, further processes were carried out using the Flye assembly.<br>

### Correction of Pacbio reads using Illumina reads

[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/bwa_alignment.sh): <br>
`if [ ! -d "$OUTPUT_DIR_TMP" ]; then`<br>
  `mkdir -p "$OUTPUT_DIR_TMP"`<br>
  `echo "Created directory: $OUTPUT_DIR_TMP"`<br>
`else`<br>
  `echo "Directory already exists: $OUTPUT_DIR_TMP"`<br>
`fi`<br>

`bwa index "$flye_assembly" `<br>
`bwa mem "$flye_assembly" "${illumina_reads}/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz" "${illumina_reads}/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz" > "${OUTPUT_DIR_TMP}/aligned.sam"`<br>
`samtools view -b "${OUTPUT_DIR_TMP}/aligned.sam" | samtools sort -o "${OUTPUT_DIR}/sorted_pacbio.bam"`<br>
`samtools index "${OUTPUT_DIR}/sorted_pacbio.bam"`<br>

`rm "${OUTPUT_DIR_TMP}/*.sam"`<br>

The code takes the following steps:<br>
1. Indexes the Flye assembly using bwa (Burrow Wheeler aligner)
2. Aligns the assembly to the Illumina reads and provides an output in a .sam file
3. Uses samtools to sort and convert the .sam file to .bam file and finally index the .bam file
4. Remove the .sam file which is no longer of use and occupies a lot of space.

### Flye assembly polishing using Illumina reads (Pilon):
[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/pilon.sh): <br>
`java -jar $PILON_HOME/pilon.jar --genome /home/izuike/output/flye_files/out_pacbio/assembly.fasta \ `<br>
`--frags /home/izuike/output/flye_files/read_alignment/sorted_pacbio.bam \ `<br>
`--outdir /home/izuike/output/flye_files/pilon/pilon_combined_genome.fasta`<br>

--genome: Indicate the location of the genome assembly that is to be polished
--frags: This point to the aligned reads in .bam format

## Annotation
Prokka was used to perform the annotation. <br>
[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/prokka.sh): <br>
`prokka \`
`--outdir /home/izuike/output/prokka_files --force \`
`--prefix genome_annotation_prokka \`
`--genus Enterococcus \`
`--species faecium \`
`--strain E745 \`
`--gram pos \`
`/home/izuike/output/flye_files/pilon/pilon_combined_genome/pilon.fasta`

**Arguments**<br>

--outdir: This specifies the output directory.<br>
--prefix: This specifies the name of the various output files.<br>
--genus: Specifies the genus of the organism being annotated.<br>
--species: Specifies the species within the genus.<br>
--strain This specifies the strain of the species.<br>

## Synteny comparison and further evaluation

### Synteny:
In order to find related species, a BLASTN homology search was done to assess synteny with a similar genome. The most appropriate match, Enterococcus faecalis, was chosen because of its sequence identity and significant e-value. The NCBI link can be found [here](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000391485.2/). 

The comparison was valuable since the strain in question was identified in a study as being connected to similar hospital-acquired diseases as E. faecium. This further supported the selection of that strain. After that, a synteny comparison was performed by using BLASTN to align the E. faecalis reference genome with the E. faecium genome that was assembled using Flye. ACT was used to assess synteny in this alignment, the E. faecium.gff annotation, and the E. faecalis Genbank file. 

Numerous syntenic blocks, some of which were precisely aligned and others of which were inverted, were found during synteny analysis between the two genomes, indicating their close genetic link. Even though these blocks are connected, their low length can indicate that the Flye assembly has flaws. 


## MUMmerplot evaluation of the Flye Assembly:
As part of the assembly validation, the polished Flye assembly was aligned with an already existing complete sequence of the E. facium using MUMmer.

[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/mummerplot.sh):<br>
``nucmer /home/izuike/output/reference_data/sequence.fasta /home/izuike/output/flye_files/out_pacbio/assembly.fasta -p /home/izuike/project_1/Genome-analysis/analysis/mummer_evaluation/numcer_output/nucmer_efaecium_output``

``mummerplot --png --prefix=/home/izuike/project_1/Genome-analysis/analysis/mummer_evaluation/mummerplot_flye_output/mummerplot_flye_output /home/izuike/project_1/Genome-analysis/anal``
``ysis/mummer_evaluation/numcer_output/nucmer_efaecium_output.delta`` <br>

**Arguments:**
- nucmer: Aligns the sequences with a focus on their similarities.
- mummerplot: Generates a plot of the alignment.

![mummerplot_flye_output](https://github.com/Aham-Izuike/Genome-analysis/assets/165133759/a6b72290-837e-40c9-9627-a62e20cbde40)

## RNA sequence mapping

In order to understand the difference in expression between the samples in the serum and the controls some additional steps were taken, one of them is the mapping of the RNA-seq reads to the assembly using BWA. The process involves the mapping with BWA, the conversion of the .sam output files to .bam for ease of use, and finally the removal of .sam files to conserve storage.<br>

[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/bwa_mapping_RNA.sh): <br> 
``bwa mem /home/izuike/output/flye_files/pilon/pilon_combined_genome/pilon.fasta \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797969_pass_1.fastq.gz \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797969_pass_2.fastq.gz > alignment_RNA_seq_paired_69.sam``<br>


``samtools view -b -o /home/izuike/output/bwa_RNA/alignment_RNA_seq_paired_69.bam alignment_RNA_seq_paired_69.sam``<br>

``rm alignment_RNA_seq_paired_69.sam``<br>

``bwa mem /home/izuike/output/flye_files/pilon/pilon_combined_genome/pilon.fasta \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797970_pass_1.fastq.gz \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797970_pass_2.fastq.gz > alignment_RNA_seq_paired_70.sam``<br>


``samtools view -b -o /home/izuike/output/bwa_RNA/alignment_RNA_seq_paired_70.bam alignment_RNA_seq_paired_70.sam``<br>

``rm alignment_RNA_seq_paired_70.sam``<br>

``bwa mem /home/izuike/output/flye_files/pilon/pilon_combined_genome/pilon.fasta \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797971_pass_1.fastq.gz \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797971_pass_2.fastq.gz > alignment_RNA_seq_paired_71.sam``<br>


``samtools view -b -o /home/izuike/output/bwa_RNA/alignment_RNA_seq_paired_71.bam alignment_RNA_seq_paired_71.sam ``<br>

``rm alignment_RNA_seq_paired_71.sam``<br>

``bwa mem /home/izuike/output/flye_files/pilon/pilon_combined_genome/pilon.fasta \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_1.fastq.gz \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_2.fastq.gz > alignment_RNA_seq_paired_72.sam``<br>


``samtools view -b -o /home/izuike/output/bwa_RNA/bh_RNA/alignment_RNA_seq_paired_72.bam alignment_RNA_seq_paired_72.sam``<br>

``rm alignment_RNA_seq_paired_72.sam``<br>

``bwa mem /home/izuike/output/flye_files/pilon/pilon_combined_genome/pilon.fasta \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797973_pass_1.fastq.gz \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797973_pass_2.fastq.gz > alignment_RNA_seq_paired_73.sam``<br>


``samtools view -b -o /home/izuike/output/bwa_RNA/bh_RNA/alignment_RNA_seq_paired_73.bam alignment_RNA_seq_paired_73.sam``<br>

``rm alignment_RNA_seq_paired_73.sam<br>``<br>

``bwa mem /home/izuike/output/flye_files/pilon/pilon_combined_genome/pilon.fasta \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797974_pass_1.fastq.gz \``<br>
``/home/izuike/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797974_pass_2.fastq.gz > alignment_RNA_seq_paired_74.sam``<br>


``samtools view -b -o /home/izuike/output/bwa_RNA/bh_RNA/alignment_RNA_seq_paired_74.bam alignment_RNA_seq_paired_74.sam``<br>

``rm alignment_RNA_seq_paired_74.sam``<br>

## Read counting and differential expression analysis

### Read counting (HTseq):
[Code snippet](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/htseq.sh): <br>
`htseq-count -f bam -r pos -s no -i ID -t CDS /home/izuike/output/bwa_RNA/serum_RNA/*.bam /home/izuike/output/prokka_files/genome_annotation_nosequence.gff  > /home/izuike/project_1/Genome-analysis/analysis/featurecounts.txt`<br>

**Arguments**<br>
- -f bam: Indicates that the input files are bam file formats
- -r pos: This specifies the method in which the files should be aligned, in this case the input should be sorted by the position within the reference.
- -s no: This indicates that the data is not strand-specific.
- -i ID: this indicates which feature on the gif file is used as the identifier
- -t CDS: This specifies that the coding sequences are the targeted feature for counting.
<br>



**Results**<br>
| Category                  | Serum 1  | Serum  2 | Serum 3  | Sample 4 | Sample 5 | Sample 6 |
|---------------------------|----------|----------|----------|----------|----------|----------|
| **__no_feature**          | 4114518  | 4394112  | 4435983  | 851457   | 822012   | 773019   |
| **__ambiguous**           | 575000   | 690218   | 614583   | 1049081  | 1150513  | 984720   |
| **__too_low_aQual**       | 214304   | 254494   | 238409   | 147184   | 138503   | 129502   |
| **__not_aligned**         | 129876   | 128365   | 138245   | 128270   | 121151   | 110335   |
| **__alignment_not_unique**| 0        | 0        | 0        | 0        | 0        | 0        |


### Differential expression analysis
Using the feature counts and the [codes for R](https://github.com/Aham-Izuike/Genome-analysis/blob/main/code/Expression_analysis.R) The top 10 regulated genes were obtained. <br>

| locus_tag      | gene | product                                                                |
|----------------|------|------------------------------------------------------------------------|
| JHOIOOCI_00725 | purS | Phosphoribosylformylglycinamidine synthase subunit PurS                |
| JHOIOOCI_00726 | purQ | Phosphoribosylformylglycinamidine synthase subunit PurQ                |
| JHOIOOCI_00724 | purC | Phosphoribosylaminoimidazole-succinocarboxamide synthase               |
| JHOIOOCI_00727 | purL | Phosphoribosylformylglycinamidine synthase subunit PurL                |
| JHOIOOCI_00728 | purF | Amidophosphoribosyltransferase                                         |
| JHOIOOCI_00729 | purM | Phosphoribosylformylglycinamidine cyclo-ligase                         |
| JHOIOOCI_00731 | purH | Bifunctional purine biosynthesis protein PurH                          |
| JHOIOOCI_00732 | purD | Phosphoribosylamine--glycine ligase                                    |
| JHOIOOCI_00730 | purN | Phosphoribosylglycinamide formyltransferase                            |
| JHOIOOCI_00785 |      | hypothetical protein                                                   
<br>
## MA plot<br>

![Maplot](https://github.com/Aham-Izuike/Genome-analysis/assets/165133759/3fbee742-43e4-4eda-a084-9db325cfa60f)



## Heatmap<br>
![Heatmap](https://github.com/Aham-Izuike/Genome-analysis/assets/165133759/9d6cf1d5-5b31-4a16-a884-ae75de461ffb)

|

