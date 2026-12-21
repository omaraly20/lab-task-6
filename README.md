# Lab Task 6 — Calculator CI

[View GitHub Actions runs](https://github.com/omaraly20/lab-task-6/actions/workflows/ci.yml)

The calculator supports addition, subtraction, multiplication and division. Run it with Python 3.12 and enter `exit` to quit.

```bash
python calculator.py
```

## Run the tests

From the repository root, run the same command used by GitHub Actions.

```bash
python -m unittest discover -s tests -v
```

The 23 unit tests cover the four operations, negative numbers, decimals, division by zero, unsupported operators and invalid operands. The project uses only the Python standard library.

## Continuous integration

[Calculator CI](.github/workflows/ci.yml) runs on Ubuntu with Python 3.12 when a push or pull request targets `main` or `master`. You can also start it manually from the Actions tab. Open the **test** job and expand **Run unit tests** to see each test result. A failed test makes the job fail.
