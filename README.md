# Computational Theory

Assessment repository for the Computational Theory module at ATU Fourth Year 2026/2027.

The work in this repository is based on the [Secure Hash Standard (FIPS 180-4)](https://doi.org/10.6028/NIST.FIPS.180-4). The main goal is to implement the SHA-256 hash function from scratch in Python and explain each step along the way.

## Contents

| File               | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| `problems.ipynb`   | Jupyter notebook containing my solutions to the problems     |
| `README.md`        | This file: overview, setup and how to run the notebook       |
| `AGENTS.md`        | Instructions for AI coding agents, as required by the module |
| `requirements.txt` | Python packages needed to run the notebook                   |
| `.gitignore`       | Files and folders excluded from version control              |

## Problems

| # | Problem                          | Summary                                                    | Issue |
| - | -------------------------------- | ---------------------------------------------------------- | ----- |
| 1 | Representing SHA-256 Data        | How words, blocks, messages and hashes are stored in Python | [#1](https://github.com/TomasTouma/Computational_Theory/issues/1) |
| 2 | SHA-256 Bitwise Operations       | `Ch`, `Maj`, `Sigma0`, `Sigma1`, `sigma0`, `sigma1`         | [#2](https://github.com/TomasTouma/Computational_Theory/issues/2) |
| 3 | Generating the SHA-256 Constants | The 64 round constants from cube roots of primes            | [#3](https://github.com/TomasTouma/Computational_Theory/issues/3) |
| 4 | Padding and Parsing Messages     | The `block_parse` generator                                 | [#4](https://github.com/TomasTouma/Computational_Theory/issues/4) |
| 5 | The Compression Function         | Message schedule and 64 rounds                              | [#5](https://github.com/TomasTouma/Computational_Theory/issues/5) |
| 6 | Complete SHA-256                 | `sha256(msg)`, tested against `hashlib`                     | [#6](https://github.com/TomasTouma/Computational_Theory/issues/6) |

## Requirements

- Python 3.9 or newer and Git
- [NumPy](https://numpy.org/) (developed and tested with NumPy 2.5.3)
- Jupyter Notebook (installed by `requirements.txt`)

## Setup

```bash
# 1. Clone the repository
git clone https://github.com/TomasTouma/Computational_Theory.git
cd Computational_Theory

# 2. (Recommended) create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux  (use python3 above if needed)

# 3. Install the dependencies
pip install -r requirements.txt

# 4. Open the notebook
jupyter notebook problems.ipynb
```

### Using uv (optional)

```bash
uv venv
uv pip install -r requirements.txt
uv run jupyter notebook problems.ipynb
```

## Running the notebook

`jupyter notebook problems.ipynb` opens the notebook in your browser. To
reproduce my results, choose **Kernel → Restart Kernel and Run All Cells**
(the exact wording depends on the Jupyter version). The whole notebook runs
in about 6 seconds.

## Use of AI Agent

I used Claude (Anthropic) as my AI agent throughout this assessment to assist with explaining 
concepts, and draft some code and Markdown cells.

## Author

Tomasz Touma (G00439630)
