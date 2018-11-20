# Bacterial Draft Genome assemble
11-20-2018 Qiyun Liang 

## 01-Sequencing

Genome DNA was extracted using OMEGA tips. Shotgun sequencing of extracted DNA was performed with Illumina HiSeq PE150 platform with 350-bp insert size at Novogene Corporation (Tianjin Sequencing Center, China).

## 02-Quality controling

Illumina raw reads were checked using [fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) and trimmed to remove the adapter sequences and low-quality bases using [trimmomatic](https://academic.oup.com/bioinformatics/article/30/15/2114/2390096) (parameter: PE -phred33 ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:38)

## 03-Scaffold assembling

### a) maybe SPAdes
Illumina raw reads, after quality Controlling, were assembled using [SPAdes](https://github.com/ablab/spades) (parameter: -k 31,41,51,61,71,81,91,101,111,121 --careful --only-assembler).

### b) maybe SOAPdenovo2
Illumina raw reads, after quality Controlling, were assembled using [SOAPdenovo2](http://soap.genomics.org.cn/soapdenovo.html). (parameter: -k 21,31,41,51,61,71,81,91,101,111,121)

### c) maybe MaSuRCA
Illumina raw reads, without any trimming, cleaning or error correction, were assembled using [MaSuRCA](https://github.com/alekseyzimin/masurca).


## 04-Gap Closing / Gap filling
Assembled scaffold reads were improved with [Assembly Improvement](https://github.com/sanger-pathogens/assembly_improvement) by [gap filling](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-13-S14-S8).

## 05-Assessing
The quality and accuracy of the acquired genomes were assessed using [QUAST](http://quast.sourceforge.net/quast)


----
## Example Code

### 01-trimmomatic command
```
java -jar trimmomatic-0.35.jar PE -phred33 \
 input_forward.fq.gz input_reverse.fq.gz \
 output_forward_paired.fq.gz output_forward_unpaired.fq.gz \
 output_reverse_paired.fq.gz output_reverse_unpaired.fq.gz \
 ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 \
 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```
*Remove adapters (ILLUMINACLIP:TruSeq3-PE.fa:2:30:10)*
*Remove leading low quality or N bases (below quality 3) (LEADING:3)*
*Remove trailing low quality or N bases (below quality 3) (TRAILING:3)*
*Scan the read with a 4-base wide sliding window, cutting when the average quality per base drops below 15 (SLIDINGWINDOW:4:15)*
*Drop reads below the 36 bases long (MINLEN:36)*

[The current trimming steps are:](http://www.usadellab.org/cms/index.php?page=trimmomatic)
	- ILLUMINACLIP: Cut adapter and other illumina-specific sequences from the read.
	- SLIDINGWINDOW: Perform a sliding window trimming, cutting once the average quality within the window falls below a threshold.
	- LEADING: Cut bases off the start of a read, if below a threshold quality
	- TRAILING: Cut bases off the end of a read, if below a threshold quality
	- CROP: Cut the read to a specified length
	- HEADCROP: Cut the specified number of bases from the start of the read
	- MINLEN: Drop the read if it is below a specified length
	- TOPHRED33: Convert quality scores to Phred-33
	- TOPHRED64: Convert quality scores to Phred-64

### 02-SPAdes command
```
spades.py -t 4 -k 31,41,51,61,71,81,91,101,111,121 --careful --only-assembler -1 forward_reads -2 reverse_reads -o spades_output
```
[SPAdes stores all output files in output_dir , which is set by the user:](https://github.com/ablab/spades#sec1.2)
	- output_dir/corrected/ directory contains reads corrected by BayesHammer in *.fastq.gz files; if compression is disabled, reads are stored in uncompressed *.fastq files
	- output_dir/scaffolds.fasta contains resulting scaffolds (recommended for use as resulting sequences)
	- output_dir/contigs.fasta contains resulting contigs
	- output_dir/assembly_graph.gfa contains SPAdes assembly graph and scaffolds paths in GFA 1.0 format
	- output_dir/assembly_graph.fastg contains SPAdes assembly graph in FASTG format
	- output_dir/contigs.paths contains paths in the assembly graph corresponding to contigs.fasta (see details below)
	- output_dir/scaffolds.paths contains paths in the assembly graph corresponding to scaffolds.fasta (see details below)

### 03-[SOAPdenovo2 command](https://github.com/aquaskyline/SOAPdenovo2)
```
# -k 21,31,41,51,61
SOAPdenovo-63mer all -s Example.config -K 41 -R -p 20 -o kmer41 1>kmer41_ass.log 2>kmer41_ass.err

# -k 71,81,91,101,111,121
SOAPdenovo-127mer all -s Example.config -K 81 -R -p 20 -o kmer81 1>kmer81_ass.log 2>kmer81_ass.err

# check number of CPU for Linux
# cat /proc/cpuinfo | awk '/^processor/{print $3}' | wc -l
```
Example.config
```
#maximal read length
max_rd_len=150
[LIB]
#average insert size
avg_ins=350
#if sequence needs to be reversed
reverse_seq=0
#in which part(s) the reads are used
asm_flags=3
#use only first <Int> bps of each read
rd_len_cutoff=150
#in which order the reads are used while scaffolding
rank=1
# cutoff of pair number for a reliable connection (at least 3 for short insert size)
pair_num_cutoff=3
#minimum aligned length to contigs for a reliable read location (at least 32 for short insert size)
map_len=32
# path to reads
q1=forward_reads.fastq
q2=reverse_reads.fastq
```
[Explain forward items:](https://github.com/aquaskyline/SOAPdenovo2)
- 1) **avg_ins**
This value indicates the average insert size of this library or the peak value position in the insert size distribution figure.
- 2) **reverse_seq**
This option takes value 0 or 1. It tells the assembler if the read sequences need to be complementarily reversed.
Illumima GA produces two types of paired-end libraries:
***a)*** forward-reverse, generated from fragmented DNA ends with typical insert size less than 500 bp; ***b)*** reverse-forward, generated from circularizing libraries with typical insert size greater than 2 Kb.
The parameter "reverse_seq" should be set to indicate this: **0, forward-reverse**; 1, reverse-forward.
- 3) **asm_flags**
This indicator decides in which part(s) the reads are used. It takes value 1(only contig assembly), 2 (only scaffold assembly), **3(both contig and scaffold assembly)**, or 4 (only gap closure).
- 4) **rd_len_cutof**
The assembler will cut the reads from the current library to this length.
- 5) **rank**
It takes integer values and decides in which order the reads are used for scaffold assembly. Libraries with the same "rank" are used at the same time during scaffold assembly.
- 6) **pair_num_cutoff**
This parameter is the cutoff value of pair number for a reliable connection between two contigs or pre-scaffolds. The minimum number for paired-end reads and mate-pair reads is 3 and 5 respectively.
- 7) **map_len**
This takes effect in the "map" step and is the minimun alignment length between a read and a contig required for a reliable read location. The minimum length for **paired-end reads and mate-pair reads is 32 and 35** respectively.

### 04-[MaSuRCA](https://github.com/alekseyzimin/masurca)
```
# -------------------------
# config.file
# note: fastq & fastq.gz
DATA
PE= pe 350 50  /FULL_PATH/frag_1.fastq  /FULL_PATH/frag_2.fastq
END

PARAMETERS
EXTEND_JUMP_READS=0
GRAPH_KMER_SIZE = auto
USE_LINKING_MATES = 0
USE_GRID=0
GRID_QUEUE=all.q
GRID_BATCH_SIZE=300000000
LHE_COVERAGE=30
LIMIT_JUMP_COVERAGE = 60
CA_PARAMETERS =  cgwErrorRate=0.25
KMER_COUNT_THRESHOLD = 1
CLOSE_GAPS=1
NUM_THREADS = 16
JF_SIZE = 200000000
SOAP_ASSEMBLY=0
END

# -------------------------

masurca config.file
./assemble.sh

```
[Explain forward parameter -> Ref](https://github.com/alekseyzimin/masurca)
```
DATA is specified as type {PE,JUMP,OTHER,PACBIO} and 5 fields:
1)two_letter_prefix 2)mean 3)stdev 4)fastq(.gz)_fwd_reads 5)fastq(.gz)_rev_reads.
```

### 05-[Assembly Improvement](https://github.com/sanger-pathogens/assembly_improvement)
```
fill_gaps_with_gapfiller -a final.scf.fasta -f forward.fastq -r reverse.fastq -g path/GapFiller.pl

# Usage: fill_gaps_with_gapfiller [options] -a <FASTA> -f <FASTQ> -r <FASTQ> -g <EXEC>
# Take in an assembly in FASTA format and reads in FASTQ format, then iteratively fill in the gaps with GapFiller.
# Required:
#    -a STR  assembly FASTA(.gz) file
#    -f STR  forward reads FASTQ(.gz) file
#    -r STR  reverse reads FASTQ(.gz) file
#    -g STR  path to GapFiller executable
# Options:
#    -i INT  insert size [250]
#    -t INT  number of threads [1]
#    -o STR  output directory [.]
#    -d      debug output []
#    -h      print this message and exit
```

### 06-Assessment
- [QUAST](http://quast.bioinf.spbau.ru/manual.html)
```
quast.py scaffold.fasta -o assessment
# quast.py scaffold.fasta -r reference.fasta -o assessment
```
