To contribute to Guidescan, follow these guidelines to set up a local environment for running the application.

## Prerequisites  
To run Guidescan locally, make sure you have the following prerequisites installed:
  
- [Conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html) (miniconda or anaconda)  
- [PostgreSQL](https://www.postgresql.org/download/) 
- [Redis](https://redis.io/docs/getting-started/installation/)   

## Setting up Guidescan Environment

1. Create a new conda environment named `guidescan` with Python version 3.10 (and `pip` installed in the environment to avoid any surprises later).
	```
	conda create --name guidescan python=3.10 pip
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


1. Clone the repository and enter it:
   ```
   git clone https://github.com/pritykinlab/guidescanpy.git
   cd guidescanpy
   ```

2. Install the package in editable mode and any optional dependencies:
   ```
   pip install -e .[web,dev]
   ```

## Install PostgreSQL and set environment variables for database connection

Install [PostgreSQL](https://www.postgresql.org/download/) for your platform and create an empty database which will hold all `guidescanpy` related tables. Make a note of the db name, username and password for this database.

Once the DB is created, set the following 4 environment variables accordingly.

- `POSTGRES_DB`: The name of the postgres database. 
- `POSTGRES_HOST`: The database host. This will be `localhost` if you installed PostgreSQL locally.  
- `POSTGRES_USER`:  The username for the database. 
- `POSTGRES_PASSWORD`: The password for the database user.

## Data Generation
Navigate to the `docker/snakemake` folder and run 
```
snakemake --cores 1 --use-conda --config max_kmers=1000 organisms=[\"sacCer3\"] enzymes=[\"cas9\"]
```
This will generate the database for `sacCer3/cas9`, which is enough for development usage. 
For full databases generation, refer to [this section](#02-generating-data).


## Configuration  

Set the remaining environment variables environment variables:
- `BAM_PATH`: Path to the bam files (`<path_to_guidescanpy>/docker/snakemake/data/databases`).
- `INDEX_PATH`: Path to the indices files (`<path_to_guidescanpy>/docker/snakemake/data/indices`).
- `CELERY_BACKEND`: The "backend" used to store the results of tasks executed by Celery workers. If you installed Redis locally, this would be `redis://localhost`.
- `CELERY_BROKER`: The "broker" used to store details about the jobs executed by Celery workers. If you installed Redis locally, this would be `redis://localhost`.

## Run Unit Tests

This step is crucial to see if guidescanpy is working correctly.
```
cd <path_to_guidescanpy>
pytest
```

  
## Run the Project

### Run Celery Worker
```
celery -A guidescanpy.tasks.app worker -l INFO
```

### Run Guidescan Web
```
guidescanpy web
```

## Installing `guidescan` (Optional)

Unless you want to download and compile [guidescan](https://github.com/pritykinlab/guidescan-cli) (the command line utility for indexing and database generation) yourself, the easiest option is to install it from `bioconda`. The command that is likely to work for most platforms is:
```
conda install -c conda-forge -c bioconda guidescan
```

Verify `guidescan` version by running `guidescan --version` on the command line. Read the [guidescan](https://github.com/pritykinlab/guidescan-cli) documentation on how to use the utility.


## Contributing to `guidescanpy`

- Make sure that `guidescanpy` is installed in developer mode as described above. **Start a new branch**.
```
cd <path_to_guidescanpy>
git checkout -b <your_awesome_branch_name>
```

- Install the [pre-commit](https://pre-commit.com/) hook. This will allow you to identify style/formatting/coding issues every time you commit your code. Pre-commit automatically formats the files in your repository according to certain standards, and/or warns you if certain best practices are not followed.
```
pre-commit install
```

- _Tweak/modify the code, make `guidescanpy` better!_ Send a PR towards the `main` branch.

Our CI will automatically run the `pre-commit` and `pytest` steps for PRs towards the protected branches, so running these steps on your local installation will prevent surprises for you later.
