To contribute to `guidescanpy`, we recommend the following steps:

- Clone and check out the `main` branch of `guidescanpy`.

- Create and activate a new conda environment with Python 3.10
```
          conda create --name guidescanpy python=3.10 && conda activate guidescanpy
```

- **Start a new branch**, install `guidescanpy` _in developer mode_, with the `dev` and `web` extras.
```
          cd <path_to_repo>
          git checkout -b <your_awesome_branch_name>
          pip install -e .[dev,web]
```

- Install the [pre-commit](https://pre-commit.com/) hook. This will allow you to identify style/formatting/coding issues every time you commit your code. Pre-commit automatically formats the files in your repository according to certain standards, and/or warns you if certain best practices are not followed.
```
         pre-commit install
```

- _Tweak/modify the code, make `guidescanpy` better!_

Our CI will automatically run the `pre-commit` and `pytest` steps for PRs towards the protected branches, so running these steps on your local installation will prevent surprises for you later.

Thank you for contributing to `guidescanpy`!