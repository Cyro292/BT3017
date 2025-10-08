# BT3017 Coursework Repository

**Student:** Amon Lennard Sisowath  
**Student ID:** A0314096E  
**Course:** BT3017

## Overview

This repository contains coursework submissions for BT3017, including tutorials and assignments covering various topics in data science, machine learning, and signal processing.

## Repository Structure

```
BT3017/
├── README.md                                    # This file
├── A0314096E_AmonLennardSisowath_Tut1.ipynb    # Tutorial 1 - Data Analysis
├── A0314096E_AmonLennardSisowath_Tut2.ipynb    # Tutorial 2 - Linear Algebra
├── A0314096E_AmonLennardSisowath_Tut4.ipynb    # Tutorial 4
├── A0314096E_AmonLennardSisowath_Tut5.ipynb    # Tutorial 5
├── A0314096E_AmonLennardSisowath_Tut7.ipynb    # Tutorial 7
├── A0314096E_AmonLennardSisowath_Tut8.ipynb    # Tutorial 8
├── Assignment1/                                # Assignment 1
│   ├── A0314096E_AmonLennardSisowath_BT3017.ipynb
│   └── data/                                   # Assignment data
├── Tutorial3/                                  # Tutorial 3 - Neural Networks
│   ├── A0314096E_AmonLennardSisowath_Tut3.ipynb
│   ├── main.py                                 # Python implementation
│   ├── Tut3_backprop_v4.pdf                   # Backpropagation notes
│   └── wheat-seeds.csv                        # Dataset
├── data/                                       # Course datasets
│   ├── myChirp.wav                            # Audio signal
│   ├── tone10000Hz.wav                       # Audio tones
│   ├── tone2000Hz.wav
│   ├── tone3000Hz.wav
│   ├── tone5000Hz.wav
│   └── wheat-seeds_with_header.csv           # Wheat seeds dataset
├── Q3.png                                     # Question 3 visualization
└── venv/                                      # Virtual environment
```

## Tutorials

### Tutorial 1 - Data Analysis
- **File:** `A0314096E_AmonLennardSisowath_Tut1.ipynb`
- **Topics:** Data manipulation with pandas, data visualization
- **Datasets:** English Premier League data (2021-2022 season)
- **Key Libraries:** pandas, numpy, matplotlib, seaborn, kagglehub

### Tutorial 2 - Linear Algebra
- **File:** `A0314096E_AmonLennardSisowath_Tut2.ipynb`
- **Topics:** Vector operations, projections, matrix operations
- **Key Concepts:** Unit vectors, vector projections, random matrices

### Tutorial 3 - Neural Networks
- **File:** `Tutorial3/A0314096E_AmonLennardSisowath_Tut3.ipynb`
- **Topics:** Neural network implementation, backpropagation
- **Dataset:** Wheat seeds classification
- **Additional Files:** `main.py` (Python implementation), `Tut3_backprop_v4.pdf` (theory notes)

### Tutorial 4-8
- **Files:** `A0314096E_AmonLennardSisowath_Tut4.ipynb` through `A0314096E_AmonLennardSisowath_Tut8.ipynb`
- **Topics:** Various data science and machine learning concepts

## Assignment 1
- **File:** `Assignment1/A0314096E_AmonLennardSisowath_BT3017.ipynb`
- **Dataset:** People.csv (social network analysis)
- **Topics:** Feature engineering, classification, social network analysis

## Datasets

### Audio Data
- **myChirp.wav:** Custom chirp signal
- **tone*.wav:** Pure tone signals at different frequencies (2000Hz, 3000Hz, 5000Hz, 10000Hz)

### Tabular Data
- **wheat-seeds_with_header.csv:** Wheat seeds dataset with features for classification
- **wheat-seeds.csv:** Same dataset without headers (used in Tutorial 3)

## Setup Instructions

### Prerequisites
- Python 3.13
- Jupyter Notebook
- Required packages (see installation below)

### Installation

1. **Clone or download this repository**

2. **Create and activate virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install required packages:**
   ```bash
   pip install pandas numpy matplotlib seaborn kagglehub
   ```

4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

### Running the Notebooks

1. Navigate to the desired tutorial or assignment notebook
2. Ensure the virtual environment is activated
3. Run all cells or execute cells individually
4. For Tutorial 1, the notebook will automatically download the Premier League dataset

## Key Libraries Used

- **pandas:** Data manipulation and analysis
- **numpy:** Numerical computing
- **matplotlib:** Basic plotting
- **seaborn:** Statistical data visualization
- **kagglehub:** Dataset downloading
- **scipy:** Scientific computing (for signal processing)
- **librosa:** Audio processing (if needed)

## Notes

- All notebooks are self-contained and include necessary data loading and preprocessing steps
- Virtual environments are provided for each major section to ensure package compatibility
- Audio files are included for signal processing exercises
- The wheat seeds dataset is used across multiple tutorials for consistency

## Contact

For questions about this coursework, please contact:
- **Student:** Amon Lennard Sisowath
- **Student ID:** A0314096E

---

*This repository contains academic coursework for BT3017. All work is original unless otherwise cited.*
