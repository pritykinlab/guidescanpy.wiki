## Installing and using `guidescanpy`

- Clone and check out the `main` branch of `guidescanpy`.
```
          git clone git@github.com:pritykinlab/guidescanpy.git
```

- Create and activate a new conda environment with Python 3.10
```
          conda create --name guidescanpy python=3.10 && conda activate guidescanpy
```

- Unless you want to download and compile [guidescan](https://github.com/pritykinlab/guidescan-cli) (the command line utility for indexing and database generation) yourself, the easiest option is to install it from `bioconda`. The command that is likely to work for most platforms is:
```
          conda install -c conda-forge -c bioconda guidescan
```

Verify `guidescan` version by running `guidescan --version` on the command line. Read the [guidescan](https://github.com/pritykinlab/guidescan-cli) documentation on how to use the utility.

- Install `guidescanpy` _in developer mode_, with the `dev` and `web` extras.
```
          cd <path_to_repo>
          pip install -e .[dev,web]
```

- Check out the installed `guidescanpy` version and see what commands are supported by running `guidescanpy` on the command line. We intend to add useful utilities to `guidescanpy` on a regular basis.

## Contributing to `guidescanpy`

- Make sure that `guidescanpy` is installed in developer mode as described above. **Start a new branch**.
```
          cd <path_to_repo>
          git checkout -b <your_awesome_branch_name>
```

- Install the [pre-commit](https://pre-commit.com/) hook. This will allow you to identify style/formatting/coding issues every time you commit your code. Pre-commit automatically formats the files in your repository according to certain standards, and/or warns you if certain best practices are not followed.
```
         pre-commit install
```

- _Tweak/modify the code, make `guidescanpy` better!_ Send a PR towards the `main` branch.

Our CI will automatically run the `pre-commit` and `pytest` steps for PRs towards the protected branches, so running these steps on your local installation will prevent surprises for you later.
