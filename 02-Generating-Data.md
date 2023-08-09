Snakemake workflow is used to initialize databases and generate required data for this project. Conda is used to automatically create software environments for rules. 

  
Here is a DAG for the workflow:  
![Snakemake DAG](https://github.com/pritykinlab/guidescanpy/blob/main/docker/snakemake/rulegraph.png)  

## Why You Need to Read this Tutorial

- Previous attempts to generate data in Docker were unsuccessful, or
- You are an actively engaged developer in this project.

If neither of these conditions applies, please proceed by following the guidelines outlined in the section [Running Guidescan in Docker](01-running-guidescan-in-docker).

## Prerequisites  
- [Conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) (miniconda or anaconda)  
- [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)

## Set environment variables
- `POSTGRES_DB`: The name of the postgres database. The default is `guidescan`.  
- `POSTGRES_HOST`: The database host. The default is `localhost`.  
- `POSTGRES_USER`:  The username for the database. The default is `scott`.  
- `POSTGRES_PASSWORD`: The password for the database user. The default is `tiger`.  
  
## Run Snakemake workflow

Navigate to the `docker/snakemake` folder. 

- To generate the full databases, use the following command:
	```
	snakemake --cores 1 --use-conda
	```
	Running this command will generate `bam` files for all available organisms and enzymes listed in [`config.json`](https://github.com/pritykinlab/guidescanpy/blob/main/docker/snakemake/config.json). Keep in mind that this process may be time and resource-intensive due to the large amount of data involved.
	
- Alternatively, users can customize the databases using the `--config` flag. You can specify the desired `organisms`, `enzymes`, and `max_kmers` to generate partial databases:
	- `max_kmers (int)`: Defines the number of kmers to generate. The default is `inf`.
	- `organisms (list)`: Generates database(s) for the specified organism(s). The default is `["sacCer3", "hg38", 	"ce11", "dm6", "mm10", "mm39", "rn6", "t2t_chm13"]`.
	- `enzymes (list)`: Generates database(s) for the specified enzyme(s). The default is `["cas9", "cpf1"]`.
 
	 For example, if you want to generate the `sacCer3/cas9` databases with only the first 1000 `kmers`, use the following command:
	```
	snakemake --cores 1 --use-conda --config max_kmers=1000 organisms=[\"sacCer3\"] enzymes=[\"cas9\"]
	```
**Note:** For development and testing purposes, we only require the `sacCer3/cas9` database to be generated.
	
## Data File Structure

After running the workflow with `--config organisms=[\"sacCer3\"]`, the output data folder should have the following structure:

	├── databases
	│   ├── cas9
	│   │   ├── sacCer3.bam
	│   │   ├── sacCer3.bam.bai	
	│   │   ├── sacCer3.bam.sorted
	│   │   ├── sacCer3.bam.sorted.bai
	│   │   └── sacCer3.sam
	│   └── cpf1
	│       ├── sacCer3.bam
	│       ├── sacCer3.bam.bai	
	│       ├── sacCer3.bam.sorted
	│       ├── sacCer3.bam.sorted.bai
	│       └── sacCer3.sam
	├── indices
	│   ├── sacCer3.index.forward
	│   ├── sacCer3.index.gs
	│   └── sacCer3.index.reverse
	├── job_status
	│   ├── add_sacCer3.txt
	│   └── init_db.txt
	├── kmers
	│   ├── cas9
	│   │   └── sacCer3.csv
	│   └── cpf1
	│       └── sacCer3.csv
	└── raw
	    ├── sacCer3_chr2acc
	    ├── sacCer3.fna
	    ├── sacCer3.fna.forward.dna
	    ├── sacCer3.fna.reverse.dna
	    └── sacCer3.gtf.gz
The `.bam.sorted` files are the databases the backend is using.