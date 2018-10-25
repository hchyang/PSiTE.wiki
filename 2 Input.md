### Preparing input data
1. There are several configuration files in directory **input** (sample_single/input, sample_multiple/input):
  * cfg_*.yaml, specifing most parameters in the simulation. The exact name is cfg_ms1mG126.yaml under folder **sample_single** and cfg_ms1mG126.yaml under folder **sample_multiple**.
  * trunk8000snvs.txt, specifing 8000 SNVs and 10 CNVs as trunk variants. These variants are extracted from mutations called from real data.
  * affiliation_tumopp_random.txt, specifing the relationship between sampled cells and the samples. This file is only required in simulating multi-regional tumor samples, so it is only present in sample_multiple/input.
  * sectors.txt, specifing the locations of each tumor sample in a population of tumor cells.

2. Two other files are required to be put into directory **input**:
  * human_g1k_v37.fasta, the fasta file of human reference genome from the website of 1000 genomes
  * NA12878.phased_snp.vcf.gz, the phased SNPs of NA12878 (Genome in a bottle consortium) from NCBI

  These files are not included here due to large size. They can be easily obtained with the command below:   
  `wget http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz && gunzip human_g1k_v37.fasta.gz && mv human_g1k_v37.fasta input/`

  `wget -O input/NA12878.raw.vcf.gz  ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/release/NA12878_HG001/latest/GRCh37/HG001_GRCh37_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_PGandRTGphasetransfer.vcf.gz`

  `zcat input/NA12878.raw.vcf.gz | awk '/^#/ || ($NF~/^[01]\|[01]/ && length($4)==1 && length($5)==1)' | gzip -c > input/NA12878.phased_snp.vcf.gz`

3. Three additional files for simulation WES samples are also required to be put into directory **input**:
  * S03723314_Probes.fa, probe sequence file obtained based on file S03723314_Probes.txt that was downloaded from https://earray.chem.agilent.com/suredesign/
  * RMNISTHS_30xdownsample_chr22_p.gzip, an example model of sequencing errors
  * S03723314_Covered_c3.bed, target bed file obtained by extracting the first three columns of file S03723314_Covered.bed that was downloaded from https://earray.chem.agilent.com/suredesign/

  These files are included in PSiTE package, under directory PSiTE/wes/example/. Please move or copy them to directory **input** and unzip S03723314_Probes.fa.gz.
