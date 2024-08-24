To contribute to `guidescanpy`, follow these guidelines to set up a local environment for running the application.

## Prerequisites  
To run `guidescanpy` locally, make sure you have the following prerequisites installed:
  
- [Conda](https://docs.anaconda.com/miniconda/miniconda-install/) (miniconda preferred) 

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

## Installation


1. Clone the repository and enter it:
   ```
   git clone https://github.com/pritykinlab/guidescanpy.git
   cd guidescanpy
   ```

2. Install the package in editable mode and any optional dependencies:
   ```
   pip install -e ".[web,dev]"
   ```

3. Install `guidescan`

   The core `guidescan` program is needed for indexing genomes and creating new databases, and it is sufficient that the binary be accessible in the activated `conda` environment. Unless you want to download and compile [guidescan](https://github.com/pritykinlab/guidescan-cli) (the command line utility for indexing and database generation) yourself, the easiest option is to install it from `bioconda`. The command that is likely to work for most platforms is:
    ```
    conda install -c conda-forge -c bioconda guidescan
    ```

   Verify `guidescan` version by running `guidescan --version` on the command line. Read the [guidescan](https://github.com/pritykinlab/guidescan-cli) documentation on how to use the utility.

4. Run tests

    This step is crucial to see if `guidescanpy` and `guidescan` are working correctly. Run: 
    ```
    cd docker/snakemake
    snakemake -F guidescan_pytest --cores 1 --use-conda --config max_kmers=1000 enzymes="[\"cas9\"]" organisms="[\"sacCer3\"]"
    ```
    This will run a workflow that generates a small amount of test data (1000 kmers) for the `sacCer3` organism and the `cas9` enzyme, and run the unit tests found in the `tests` folder.

## Generate sample data

   To start working on `guidescanpy`, we will likely need some real data.

   "Data" in `guidescanpy` comprises of:

       - A relational database to store chromosome and gene information for organisms. By default this is a local `sqlite` database (`guidescan.db`).
       - BAM files that store on-target and off-target information for an organism + enzyme combination. For example, the `sacCer3` organism + the `cas9` enzyme combination will make up a single `.bam` file.
       - *Index* files that allow `guidescan` to quickly search an organism's genomic sequence. For example, the `sacCer3` organism's sequence will have a single index (each index is made up of 3 files, as we'll see shortly).

   To generate sample data for `sacCer3/cas9`, repeat the step we ran in (4) above, but with a couple of minor variations (without the `guidescan_pytest` and `--config max_kmers=1000` part):
    ```
    cd docker/snakemake
    snakemake -F --cores 1 --use-conda --config enzymes="[\"cas9\"]" organisms="[\"sacCer3\"]"
    ```

    This step will likely take 20-30 minutes. (In the meantime, you might want to run `guidescan download` in a separate terminal and see how it works - this utility allows you to download indices/bam files directly from our website without having to generate them yourself).

    > conda activate guidescan
    > guidescan download
    > guidescan download --type index --item sacCer3
    > guidescan download --type database --item sacCer3_cas9

## Running the web application

The [guidescan.com](guidescan.com) website is made up of two parts - a [Flask](https://flask.palletsprojects.com/en/3.0.x/) component which is the main web application, and a [Celery](https://docs.celeryq.dev/) task management component which handles long-running requests on the website. To start both of these, open up two terminal windows, and run the following commands:

    ```
    --- Terminal 1 ---
    conda activate guidescan
    guidescan worker

    --- Terminal 2 ---
    conda activate guidescan
    guidescan web
    ```

Make a note of the 
### Run Celery Worker
```
celery -A guidescanpy.tasks.app worker -l INFO
```

### Run Guidescan Web
```
guidescanpy web
```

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

---

When you are done with the development, deactivate the `guidescan` environment and return to `(base)` by the following command:
```
conda deactivate
```