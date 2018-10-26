# A demo on the usage of PSiTE 

Here we show a step-by-step illustration of how to use PSiTE to generate data and evaluate
related tools. 

## System configuration

### Hardware 
- A 32 or 64 bit computer
- 64 GB RAM 
- 16 CPUs
- 1 TB disk space

### Software 
- Linux OS  
- [PSiTE](https://github.com/hchyang/PSiTE) (Python 3)
- Tools for generating a cell genealogy tree
  - [ms](http://home.uchicago.edu/rhudson1/source/mksamples.html)
  - [tumopp](https://github.com/heavywatal/tumopp)
- Tools for mutation calling
  - [mutect in gis-rpd pipeline](https://github.com/gis-rpd/pipelines/releases/tag/2017-10), which includes the following tools:
    - bcftools: 1.3  
    - bedtools: 2.25.0 (also used for comparison)  
    - bwa: 0.7.15
    - gatk: 3.1.1
    - htslib: 1.3
    - mutect: 1.1.7
    - sambamba: 0.6.5
    - samtools: 1.3
    - snpeff: 4.2   
  - [sequenza](http://www.cbs.dtu.dk/biotools/sequenza/): 2.1.2 (Python 2.7)  
- Tools for clonal decomposition
  - [PyClone 0.13.0](https://bitbucket.org/aroth85/pyclone/wiki/Home) (Python 2.7)

  
## File organization
Suppose the organization of the input and output is as follows:
  - **sample_single**: for single tumor sample
    - **input**: folder containing input files
    - **output**: folder containing output files of PSiTE
    - **mutect_output**: folder containing output files of running Mutect
    - **sequenza_output**: folder containing output files of running Sequenza
    - **pyclone_output**: folder containing output files of running PyClone
    - **comparison**: folder containing output files of evaulating different tools
    - **scripts**: folder containing scripts used for analysis
  - **sample_multiple**: for multi-regional tumor sample
    - **input**: folder containing input files
    - **mutect_output**: folder containing output files of running Mutect
    - **sequenza_output**: folder containing output files of running Sequenza
    - **pyclone_output**: folder containing output files of running PyClone
    - **comparison**: folder containing output files of evaulating different tools
    - **output**: folder containing output files
    - **scripts**: folder containing scripts used for analysis

Some of the input data and all the necessary scripts are available at https://github.com/hchyang/PSiTE/tree/master/example.

The tutoral **strictly** follows the file organization here. So if the file organization is different, you have to change the scripts. 


## Test Procedures
  The following pages illustrate how to use PSiTE to simulate tumor samples and use the simulated data to benchmark clonal decomposition methods.