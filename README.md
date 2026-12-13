# Python and Pandas Practice

A set of Jupyter notebooks for learning Python fundamentals and practicing introductory pandas data analysis. The material is split into a Python basics track and a Pandas track.

## Getting started

Install Python 3, Jupyter, pandas, and NumPy, then launch Jupyter Lab from the repository:

```bash
python -m pip install jupyter pandas numpy
jupyter lab
```

Open the notebooks in the order shown below and run their cells from top to bottom. The notebooks build on variables created in earlier cells.

The Pandas notebooks load `내국인 생활인구.csv` with CP949 encoding. If Jupyter starts from the repository root, adjust the CSV path in those cells to `판다스 연습/내국인 생활인구.csv`, or start Jupyter from the `판다스 연습` directory so the existing relative path resolves.

## Python fundamentals

Work through the notebooks in `파이썬 연습/`:

1. `1. 주피터 노트북 간략한 사용법.ipynb` introduces notebook cells and common shortcuts.
2. `2. 기본 자료형과 변수.ipynb` covers numbers, strings, booleans, variables, operators, and string indexing and slicing.
3. `3. 컨테이너 자료형 (list, dict).ipynb` practices creating, reading, updating, and deleting list and dictionary values.
4. `4. 조건문.ipynb` introduces `if`, `elif`, `else`, comparisons, and truthy or falsy values.
5. `5. 반복문.ipynb` covers `while`, `for`, `break`, and `continue`.
6. `6. 함수.ipynb` covers parameters, default values, multiple return values, and variable scope.
7. `7. 연습문제.ipynb` applies the basics to formatting strings, filtering lists, dictionaries, loops, and functions.

## Pandas and NumPy

Continue with `판다스 연습/`:

1. `1. Pandas, Numpy 설치.ipynb` introduces the libraries and contains the original version-pinned installation examples (`pandas==1.3.4` and `numpy==1.20.3`). Check compatibility with your Python version before using those pins.
2. `2. Pandas의 핵심 자료형 Series, DataFrame .ipynb` builds Series and DataFrames, reads the population CSV, and practices indexing, selecting, filtering, editing, and dropping data with column names, `loc`, and `iloc`.
3. `3. Pandas DataFrame의 다양한 기능.ipynb` demonstrates aggregation, `apply`, concatenation, duplicate and missing-value handling, and basic plots.
4. `4. Pandas 연습 문제-Solution.ipynb` works through a data-cleaning and visualization exercise using the included population data: rename columns, set and sort a date index, filter records, calculate male population totals and percentages, and plot a time series.

The CSV used by these exercises is `판다스 연습/내국인 생활인구.csv`.
