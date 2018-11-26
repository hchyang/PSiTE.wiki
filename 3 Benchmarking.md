### Benchmarking with output of PSiTE
The following steps illustrate how to utilize the output of PSiTE to evaluate mutation detection tools and clonal decomposition tools. 

#### Evaluating SNV detection tool (Mutect)
- Call SNVs with Mutect 

  After installing the [GIS RPD pipeline](https://github.com/gis-rpd/pipelines) (Version 2017-10), the following command can be used to run mutect. The GIS RPD pipeline combines multiple tools to do mutation calling. The output folder *mutect_output* will be automatically created by the pipeline. Users may also use other approaches to get the results of Mutect on the simulated data. 
 
  - For single tumor sample   
    `rpd/pipelines/pipelines.2017-10/run mutect --normal-fq1 output/wes_reads/merged/wessim_normal_1.fastq.gz --normal-fq2 output/wes_reads/merged/wessim_normal_2.fastq.gz --tumor-fq1 output/wes_reads/merged/wessim_tumor_1.fastq.gz --tumor-fq2 output/wes_reads/merged/wessim_tumor_2.fastq.gz -t WES -l input/S03723314_Covered_c3.bed -o mutect_output --name mutect_output -v --restarts 0`
    
  - For multi-regional tumor sample   
    ```
    for i in {1..5..1}; do
      rpd/pipelines/pipelines.2017-10/run mutect --normal-fq1 output/wes_reads/merged/wessim_normal_1.fastq.gz --normal-fq2 output/wes_reads/merged/wessim_normal_2.fastq.gz --tumor-fq1 output/wes_reads/merged/wessim_sct"$i"_1.fastq.gz --tumor-fq2 output/wes_reads/merged/wessim_sct"$i"_2.fastq.gz -t WES -l input/S03723314_Covered_c3.bed -o mutect_output/sct"$i" --name sct"$i" -v --restarts 0
    done
    ``` 
    
- Compare SNVs in exome region with the simulated SNVs  
  The script cmp_snv.sh is used to get a brief summary of SNV precitions, including false positive and false negative predictions.
  
  - For single tumor sample                    
  `bash scripts/cmp_snv.sh mutect_output/out/variants/ output/phylovar_snvs/tumor.snv snv_stats.txt`
  
  - For multi-regional tumor sample   
  ```
  for i in {1..5..1}; do
    bash scripts/cmp_snv.sh mutect_output/sct"$i"/out/variants/ output/phylovar_snvs/sct"$i".snv snv_stats_sct"$i".txt 
  done
  ```

#### Evaluating CNV detection tool (Sequenza)
- Call CNVs with sequenza. 

  A Snakemake pipeline (Snakefile_sequenza_wes) to run Sequenza is provided in *scripts*. A wrapper script run_sequenza.sh is used to execute the pipeline. Please use **Python 2** to run Sequenza pipeline.  The output will be put in folder *sequenza_output*. Please create this folder if it does not exist. Note that script run_sequenza.sh requires the **absolute** paths of directories.
   
  - For single tumor sample  
  `
  bash scripts/run_sequenza.sh  $PWD/mutect_output/ $PWD/sequenza_output/
  `
  
  - For multi-regional tumor sample   
  ```
  for i in {1..5..1}; do
    bash scripts/run_sequenza.sh $PWD/mutect_output/sct"$i" $PWD/sequenza_output/sct"$i" 
  done
  ```
  
- Compare CNVs in exome region with the simulated CNVs   
  The script cmp_cnv.sh is used to get a brief summary of CNV precitions, including predicted ploidy, purity, false positives, and false negatives. It will call script compare_cnv.py to compute the overlap between predicted CNVs and simulated CNVs. This script is from paper *"Rieber, N., Bohnert, R., Ziehm, U. and Jansen, G., 2017. Reliability of algorithmic somatic copy number alteration detection from targeted capture data. Bioinformatics, 33(18), pp.2791-2798"*.    
  
  - For single tumor sample    
  `bash scripts/cmp_cnv.sh sequenza_output/output/sequenza/sample/ output/phylovar_cnvs/tumor.cnv cnv_stats.txt`
  
  - For multi-regional tumor sample   
  ```
  for i in {2..5..1}; do
    bash scripts/cmp_cnv.sh sequenza_output/sct"$i"/output/sequenza/sample/ output/phylovar_cnvs/sct"$i".cnv cnv_stats_sct"$i".txt 
  done  
  ```
  
#### Evaluating clonal decomposition tool (PyClone)  
- Run PyClone based on the output of Mutect and Sequenza. The output will be put in folder *pyclone_output*. Please create this folder if it does not exist.

    - For single tumor sample    
      ```  
      # Prepare the input for PyClone. The output file is pyclone_output/input.tsv. 
      python scripts/combine_snv_cnv.py -g -m mutect_output/out/variants/mutect.PASS.vcf.gz -c sequenza_output/output/sequenza/sample/output_segments.txt -s input -o pyclone_output/input.tsv -f 0.1 -p 6 -d 5 &> pyclone_output/prepare_input.log

      # Run PyClone     
      PyClone run_analysis_pipeline --density pyclone_binomial--prior major_copy_number --num_iters 100000 --burnin 50000  --tumour_contents 0.6 --in_files pyclone_output/input.tsv --working_dir pyclone_output/ --min_cluster_size 2 --seed 123 &> pyclone_output/setup_analysis.log
      ```
      
  - For multi-regional tumor sample 
    ```
    # Prepare the input for PyClone. The output file is pyclone_output/sct*.tsv. 
    for i in {1..5..1}; do
     python scripts/combine_snv_cnv.py -g -m mutect_output/sct"$i"/out/variants/mutect.PASS.vcf.gz -c sequenza_output/sct"$i"/output/sequenza/sample/output_segments.txt -s sct"$i" -o pyclone_output/sct"$i".tsv -f 0.1 -p 6 -d 5 &> pyclone_output/prepare_input_sct"$i".log
    done  
    
    # Run PyClone     
    PyClone run_analysis_pipeline --density pyclone_binomial --prior major_copy_number --num_iters 100000 --burnin 50000  --tumour_contents 0.6 0.6 0.6 0.6 0.6 --in_files pyclone_output/sct1.tsv pyclone_output/sct2.tsv pyclone_output/sct3.tsv pyclone_output/sct4.tsv pyclone_output/sct5.tsv --working_dir pyclone_output/ --min_cluster_size 2 --seed 123 &> pyclone_output/setup_analysis.log
    ```

- Evaluate the results of PyClone.
  - Visualize the tree generated by *phylovar*. 

    This can be done by calling script parse_tree_single.R. There will be a PDF file (clone_assign.pdf) generated under folder *output*. This file shows the tree generated by *phylovar*, highlighting the top clades (at most 10) in the tree whose CCF (Cancer Cell Fraction) is no less than 0.2. This visualization can be used verify the phylogeny of the predicted clones.
  
    - For single tumor sample   
      `Rscript scripts/parse_tree_single.R`
      
    - For multi-regional tumor sample    
      Please move tumor.tipnode.map from output/ back to output/tipnode_samples.map/ if it was moved before.    
      `move output/tumor.tipnode.map output/tipnode_samples.map/`      
      `Rscript scripts/parse_tree_multiple.R`
      
      
  - Compare the results of PyClone with simulated truth.   
    The script cmp_clone.sh is used to get a brief summary of clonal decompositions. It will call script compare_clone.R to compute metrics about the quality of mutaional clustering and visualize the mutation assignment across simulated clones and clones predicted by PyClone.  
    
    - For single tumor sample   
      `bash scripts/cmp_clone.sh Y`

    - For multi-regional tumor sample    
      `bash scripts/cmp_clone.sh N`
        
## Note
With WGS data of tumor sample, the evaluation procedure is similar. There are only slight differences.

In the evaluation of mutation calling tools, there is no need to extract mutations overlapping with the exome region. 

In the running of clonal decomposition tools, due to the heavy computational burden, it is better to use only a subset of predicted mutations.
