### Preparing the cell genealogy tree of tumor sample

The cell genealogy tree of tumor sample is the backbone of the simulation. It is **important** to generate a tree which reasonably simulates the evolution of a tumor population.

- For single tumor sample    

  The cell genealogy tree can be generated with program *[ms](http://home.uchicago.edu/rhudson1/source/mksamples.html)*. We assume that the tumor population started to grow from a pre-malignant tissue with 1000 cells (N<sub>0</sub>). It rapidly expanded to a tumor with 100 million cells (N<sub>t</sub>) in about 2 years. If the number of generations in two years is 365, If we measure time in 4N<sub>e</sub> generations (N<sub>e</sub>=1000), the time in coalescent unit (t) is 0.09125 (t/4N<sub>e</sub>). Then the growth rate measured in coalescent unit is about 126.169 (log(N<sub>t</sub>/(tN<sub>0</sub>)). Hence, the coalescent tree of one million tumor cells which are sampled from this tumor was generated with the following command:   
  `ms 1000000 1 -G 126.169 -T -seed 123 456 789 | tail -n1 > ms1mG126.tree`
    
- For multi-regional tumor sample  

  The cell genealogy tree can be generated with program *[tumopp](https://github.com/heavywatal/tumopp)*. We assume the tumor population of 10 million cells had birth rate 1, death rate 0.2, and migration rate 2.0. The new cells were randomly placed in the neighborhood of the parent cell. The evolutionary process of this population can be simulated with the following command:    
  `tumopp -C hex -N 10000000 -d 0.2 -m 2.0 -P random -o input`  
  
  The output of tumopp are put in folder input. There are 2 output files: program_options.conf, which reecords the parameters used in the simulation; population.tsv.gz which contains the information for each cell in the final population.
  
  Then five samples each with around 60000 cells can be extracted from the population with the command below. Given input/sectors_loci.txt (see next sector for details), the script scripts/tumopp2ms.py will output the sample tree (input/tumopp_subtree.nhx) and the relationship between cells and sample (input/sampled_ids.txt).  
    `zcat input/population.tsv.gz | python scripts/tumopp2ms.py -s input/sectors_loci.txt -S input/sampled_ids.txt -t input/tumopp_subtree.nhx -`

  The extracted sample tree is in NHX format, which cannot be processed by *phylovar* for now. It has to be converted to the NEWICK format that can be accepted by *phylovar*. The NEWICK tree can be obtained via running nhx2nwk.R.  
  `Rscript scripts/nhx2nwk.R`   
  When the sample tree is large, it may take a very long time to convert a NHX tree to a NEWICK tree. In this case, the NEWICK tree can be obtained via running nhx2nwk.py.  
  `python scripts/nhx2nwk.py`
  
  In addition, an affiliation file, required by *phylovar*, can be created from input/sampled_ids.txt with script write_affiliation.R.    
  `Rscript scripts/write_affiliation.R`
    
### Preparing other input data

- There are several configuration files in directory *input* (sample_single/input, sample_multiple/input):
  * cfg_*.yaml, specifing most parameters in the simulation. The exact name is cfg_ms1mG126.yaml under folder *sample_single* and cfg_tumopp.yaml under folder *sample_multiple*. This file is the most **important** configuration file in the simulation. You may need to run *phylovar* twice or more times to get desired parameters before proceeding to the subsequent steps.
  
  * trunk8000snvs.txt, specifing 8000 SNVs and 10 CNVs as trunk variants. These variants were extracted from mutations called from real data.

  * affiliation_tumopp_random.txt, specifing the relationship between sampled cells and the samples. It can be obtained by the provided script file write_affiliation.R. This file is only required in simulating multi-regional tumor samples, so it is only present in sample_multiple/input. 

  * sectors_loci.txt, specifing the locations of each tumor sample in a population of tumor cells. This file is only required in simulating multi-regional tumor samples, so it is only present in sample_multiple/input.


- Two other files are required to be put into directory *input*:
  * human_g1k_v37.fasta, the fasta file of human reference genome from the website of 1000 genomes
  
  * NA12878.phased_snp.vcf.gz, the phased SNPs of NA12878 (Genome in a bottle consortium) from NCBI

  These files are not included here due to large size. They can be easily obtained with the command below: 
    
  `wget http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz && gunzip human_g1k_v37.fasta.gz && mv human_g1k_v37.fasta input/`

  `wget -O input/NA12878.raw.vcf.gz  ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/release/NA12878_HG001/latest/GRCh37/HG001_GRCh37_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-X_v.3.3.2_highconf_PGandRTGphasetransfer.vcf.gz`

  `zcat input/NA12878.raw.vcf.gz | awk '/^#/ || ($NF~/^[01]\|[01]/ && length($4)==1 && length($5)==1)' | gzip -c > input/NA12878.phased_snp.vcf.gz`

- Three additional files for simulation WES samples are also required to be put into directory *input*:
  * S03723314_Probes.fa, probe sequence file obtained based on file S03723314_Probes.txt that was downloaded from https://earray.chem.agilent.com/suredesign/
  
  * RMNISTHS_30xdownsample_chr22_p.gzip, an example model of sequencing errors
  
  * S03723314_Covered_c3.bed, target bed file obtained by extracting the first three columns of file S03723314_Covered.bed that was downloaded from https://earray.chem.agilent.com/suredesign/

  These files are included in PSiTE package, under directory PSiTE/wes/example/. Please move or copy them to directory *input* and **unzip** S03723314_Probes.fa.gz.

- One file is used in evaluating CNC predictions
  * human_g1k_v37.gnome, a genome file required by bedtools to enforce consistent chromosome sort order across input files. 
      
### Simulating tumor sequencing data with PSiTE
The following steps illustrate how to use PSiTE to simulate single-sector and multiple-sector tumor samples, which will be used in evaluating tools in mutation detection and clonal decomposition.
Only WES sample are simulated here. The processing of WGS samples is similar. 

- Run *vcf2fa* to get the (normal) germline genomes of a female individual, by integrating germline SNPs into the human reference genome. The generated normal genomes can be *reused* by different runs of the other steps of PSiTE, if the sample is from the sample individual.

  `psite.py vcf2fa --vcf input/HG001_GRCh37_GIAB_phased_snp.vcf.gz --reference input/human_g1k_v37.fasta --output output/normal_fa --autosomes 1..22 --sex_chr X,X`

  The ouput of this step are stored in directory output/normal_fa, including two files: normal.parental_0.fa, normal.parental_1.fa.

- Run *phylovar* to simulate somatic variants of the sample.
    - For single tumor sample,     
    `psite.py phylovar --tree input/ms1mG126.tree --config input/cfg_ms1mG126.yaml --trunk_vars input/trunk8000snvs.txt --purity 0.6 --sex_chr X,X --prune 0.05 --nodes_vars output/nodes_vars.txt --snv_genotype output/snv_genotype.txt --ind_cnvs output/cnv_genotype.txt --cnv_profile output/cnv_profile.txt --nhx output/tree.nhx --nodes_ccf output/nodes_ccf.txt  --map output/tipnode_samples.map --chain output/tumor_chain --snv output/phylovar_snvs --cnv output/phylovar_cnvs --log output/phylovar.log --random_seed 123456`

    - For multi-regional tumor sample,    
    `psite.py phylovar --affiliation input/affiliation_tumopp_random.txt --tree input/tumopp_subtree.nhx --config input/cfg_tumopp.yaml --trunk_vars input/trunk8000snvs.txt --purity 0.6 --sex_chr X,X --prune 0.05 --nodes_vars output/nodes_vars.txt --snv_genotype output/snv_genotype.txt --ind_cnvs output/cnv_genotype.txt --cnv_profile output/cnv_profile.txt --nhx output/tree.nhx --nodes_ccf output/nodes_ccf.txt  --map output/tipnode_samples.map --chain output/tumor_chain --snv output/phylovar_snvs --cnv output/phylovar_cnvs --log output/phylovar.log --random_seed 123456 `

  __Mutiple runs of *phylovar* may be needed__ to get the desired distribution of somatic mutations, by tuning the parameters in the YAML file.
  
  To check the number of simulated SNVs and CNVs along the (pruned) tree generated by *phylovar*, please run script check_phylovar.sh.    
  `bash scripts/check_phylovar.sh`     
  
  The major difference of parameters between generating single tumor sample and multi-regional tumor sample is that an affiliation file is required for generating multi-regional tumor sample.
  
  The output of this step, stored in directory *output*, include 4 folders (tipnode_samples.map,  tumor_chain, phylovar_snvs, and phylovar_cnvs) and 7 files (nodes_vars.txt, snv_genotype.txt, cnv_genotype.txt, cnv_profile.txt, nodes_ccf.txt, tree.nhx, and phylovar.log).
  *These files contain important information for benchmarking clonal decomposition methods.*

  
- Run *chain2fa* to build the genomes of tumor cells (represented by the leaves in the pruned tree) in the sample. The commands for this step are the same for generating single tumor sample and multi-regional tumor sample.

  `psite.py chain2fa --chain output/tumor_chain --normal output/normal_fa/normal.parental_0.fa,output/normal_fa/normal.parental_1.fa --cores 16 --output output/tumor_fa`

  The ouput are stored in directory *output/tumor_fa*, including the FASTA files for each tumor subclone: nodeX.parental_0.fa, nodeX.parental_1.fa, where X is the ID of a tip node in the tree generated by *phylovar*.


- Run *fa2wes* to simulate WES reads. 
  When generating multi-regional tumor sample, please move tumor.tipnode.map from output/tipnode_samples.map/ if you do not want to generate single tumor sample at the same time.
  `move output/tipnode_samples.map/tumor.tipnode.map output/`

  `psite.py fa2wes --normal output/normal_fa --tumor output/tumor_fa --map output/tipnode_samples.map --tumor_rdepth 100 --normal_rdepth 100 --simulator wessim --probe input/S03723314_Probes.fa --error_model input/RMNISTHS_30xdownsample_chr22_p.gzip --target input/S03723314_Covered_c3.bed --cores 16 --output output/wes_reads -g output/fa2wes.log --random_seed 1320828170`

  The ouput are stored in directory *output/wes_reads*, including two subfolder normal and tumor, storing the FASTQ files of normal sample and tumor sample, respectively. 
  
  The normal samples are named as wessim_normal_1.fq.gz and wessim_normal_2.fq.gz. 
  
  For single tumor sample, the tumor samples are named as
  wessim_tumor_1.fq.gz and wessim_tumor_2.fq.gz. 
  
  For multi-regional tumor sample, the tumor samples are named as
  wessim_sctX_1.fq.gz and wessim_sctX_2.fq.gz, where X is the number of the samples (from 1 to 5).
