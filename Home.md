# Welcome to the Excy Wiki!

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
   - [Installation](#installation)
   - [Usage](#usage)
3. [Contributing](#contributing)
   - [Bug Reports](#bug-reports)
   - [Feature Requests](#feature-requests)
   - [Pull Requests](#pull-requests)
4. [License](#license)

## Introduction

Excy is a Python tool designed to simplify the process of comparing and extracting data from Excel files. Excy offers a user friendly interface from which the user can select on how to proceed with excy. This wiki provides documentation and guides on installing, using, and contributing to the Excy project.

During the Excel comparison operation, Excy will identify the column value and prompt the user to select the column name of his or her preference. Once the answer is given, Excel will go ahead and check for the existence of values from the first Excel to the second Excel. Excy is more tailored towards identifying similar values in similar Excel, for example, to compare the list of older employees to that of newer ones to understand who all are still working with the company after so many years 😄. During both operations, Excy will print the entire row where it has found a match.
Duri

## Getting Started

### Installation

To use Excy, follow these simple steps:

1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/SCR1P7K1DD13/Excy.git
   cd Excy
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Usage

Run Excy by executing the script and follow the prompts:

```bash
python excy.py
```

Excy will ask you for the paths of two Excel files, the column to search, and where to save the results. Once the process is complete, the results will be saved in a new Excel file.

## Contributing

We welcome contributions to make Excy even better! Here's how you can contribute:

### Pull Requests

If you want to contribute directly to the codebase, feel free to [submit a pull request](link-to-pull-requests). Make sure to follow our [contribution guidelines](link-to-contributing).

## License

This project is licensed under the [MIT License](link-to-license).

