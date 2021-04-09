E. coli genome was used for spike-in quantitative analysis.

### 1.Reference Genome Preparing
The E. coli genome is used as a chromosome of the reference genome to participate in the alignment.
```
cat RefGenome.fasta EcoliGenome.fasta >RefGenome_EcoliGenome.fasta
bowtie2-build --threads 10 RefGenome_EcoliGenome.fasta RefGenome_EcoliGenome
```
Adapter Cutting and Tail Trimming, Alignment, Duplicates Removing, Strand Splitting, Peak Calling are the same as the normal protocols.