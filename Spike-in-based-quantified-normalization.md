E. coli genome was used for spike-in quantitative analysis.

### 1.Reference Genome Preparing
The E. coli genome is used as a chromosome of the reference genome to participate in the alignment.
```
cat RefGenome.fasta EcoliGenome.fasta >RefGenome_EcoliGenome.fasta
bowtie2-build --threads 10 RefGenome_EcoliGenome.fasta RefGenome_EcoliGenome
```
Adapter Cutting and Tail Trimming, Alignment, Duplicates Removing, Strand Splitting, Peak Calling are the same as the normal protocols.
### 2.Spike-in Scale Factor Calculating
```
#E. coli total reads, BW25113 is the E. coli chromosome name, please assign this to fit needs.
samtools idxstats test.sort.paird_dup.bam|grep 'BW25113'|awk '{print $3}'  
#ref genome total reads, Chr is the prefix of the reference genome chromosome name, please assign this to fit needs.
samtools idxstats test.sort.paird_dup.bam|grep -P 'Chr\d'|awk '{sum+=$3}END{print sum}' 
```