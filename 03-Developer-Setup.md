To contribute to Guidescan, follow these guidelines to set up a local environment for running the application.

## Prerequisites  
To run Guidescan locally, make sure you have the following prerequisites installed:
  
- [Conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) (miniconda or anaconda)  
- [PostgreSQL](https://www.postgresql.org/download/) 
- [Redis](https://redis.io/docs/getting-started/installation/)   

## Setting up Guidescan Environment

1. Create a new conda environment named `guidescan` with Python version 3.10.
	```
	conda create --name guidescan python=3.10
	```
2. Activate the environment.
	```
	conda activate guidescan
	``` 
	The command prompt will change to indicate the new conda environment by prepending `(guidescan)`.

3. When you are done with the development, deactivate the `guidescan` environment and return to `(base)` by the following command:
	```
	conda deactivate
	```

## Installation
Install the package and add optional dependencies from source
```
pip install git+https://github.com/pritykinlab/guidescanpy.git#egg=guidescanpy[web,dev]
```

## Data Generation
Navigate to the `docker/snakemake` folder and run 
```
snakemake --cores 1 --use-conda --config organisms=[\"sacCer3\"] enzymes=[\"cas9\"]
```
This will generate the database for `sacCer3/cas9`, which is enough for development usage. 
For full databases generation, refer to [this section](#02-generating-data).


## Configuration  

**Environment Virables**

Set the following environment variables:
- `BAM_PATH`: Path to the bam files, commonly as  `path-to-guidescanpy/docker/snakemake/data/databases`
- `INDEX_PATH`: Path to the indices file, commonly as `path-to--guidescanpy/docker/snakemake/data/indices`
- `CELERY_BACKEND`: The backend used to store the of asynchronous tasks executed by Celery workers, commonly as `redis://localhost`
- `CELERY_BROKER`: The broker in Celery, commonly as redis://localhost
- `POSTGRES_DB`, `POSTGRES_HOST`, `POSTGRES_PASSWORD`, `POSTGRES_USER`: Configure them according to the parameters listed in [Generating Data](02-generating-data#set-environment-variables).


  
## Run the Project

### Run Celery Worker
	```
	celery -A guidescanpy.tasks.app worker -l INFO
	```

### Run Guidescan Web
	```
	guidescanpy web
	```