# Python Libraries for Data Science & AI

A comprehensive guide to essential Python libraries for data science, statistical analysis, and artificial intelligence.

---

## 1. **Pandas**
**File:** `1_pandas_zero_to_hero.ipynb`

### Overview
Pandas is the fundamental library for data manipulation and analysis in Python. It provides high-performance, easy-to-use data structures and data analysis tools.

### Key Features
- **DataFrames & Series**: Primary data structures for working with tabular and time-series data
- **Data Cleaning**: Handle missing values, duplicates, and data type conversions
- **Data Transformation**: Filtering, sorting, merging, and reshaping datasets
- **Aggregation & Grouping**: Perform complex group-by operations and aggregations
- **Time Series Analysis**: Built-in support for time-indexed data
- **I/O Tools**: Read/write from CSV, Excel, SQL databases, JSON, and more

### Use Cases
- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature engineering
- Data aggregation and summarization

### Common Operations
```python
import pandas as pd
df = pd.read_csv('data.csv')
df.groupby('category').sum()
df[df['value'] > 100]
```

---

## 2. **NumPy**
**File:** `2_numpy_zero_to_hero.ipynb`

### Overview
NumPy is the foundational package for numerical computing in Python. It provides support for large, multi-dimensional arrays and matrices along with mathematical functions.

### Key Features
- **N-dimensional Arrays**: Efficient storage and manipulation of large numerical datasets
- **Mathematical Functions**: Comprehensive set of mathematical operations
- **Linear Algebra**: Matrix operations, eigenvalues, decompositions
- **Random Number Generation**: Tools for statistical distributions
- **Vectorization**: Perform operations on entire arrays without explicit loops
- **Performance**: C-based implementation for speed

### Use Cases
- Numerical computations
- Linear algebra operations
- Matrix manipulations
- Foundation for other libraries (Pandas, Scikit-learn, etc.)

### Common Operations
```python
import numpy as np
arr = np.array([1, 2, 3, 4, 5])
matrix = np.random.rand(3, 3)
np.dot(matrix, arr)
```

---

## 3. **Matplotlib**
**File:** `3_matplotlib_zero_to_hero.ipynb`

### Overview
Matplotlib is the primary plotting library for Python. It provides comprehensive tools for creating static, animated, and interactive visualizations.

### Key Features
- **2D Plotting**: Line plots, scatter plots, bar charts, histograms, etc.
- **Customization**: Full control over colors, markers, line styles, and labels
- **Subplots**: Create multiple plots in a single figure
- **3D Plotting**: Basic 3D visualization capabilities
- **Saving Figures**: Export to various formats (PNG, PDF, SVG, etc.)
- **Integration**: Works seamlessly with NumPy and Pandas

### Use Cases
- Data visualization and exploration
- Creating publication-quality figures
- Exploratory Data Analysis (EDA)
- Reporting and presentations

### Common Operations
```python
import matplotlib.pyplot as plt
plt.plot(x, y)
plt.scatter(x, y)
plt.hist(data)
plt.show()
```

---

## 4. **Seaborn**
**File:** `4_seaborn_zero_to_hero.ipynb`

### Overview
Seaborn is a statistical data visualization library built on top of Matplotlib. It provides a high-level interface for drawing attractive and informative statistical graphics.

### Key Features
- **Statistical Plots**: Regression plots, distribution plots, categorical plots
- **Color Palettes**: Beautiful default color schemes and palette tools
- **Correlation Matrices**: Easy heatmap visualization with `clustermap`
- **Categorical Visualization**: Box plots, violin plots, strip plots, etc.
- **Figure-level Functions**: Multi-plot grids for complex visualizations
- **Integration with Pandas**: Direct DataFrames support

### Use Cases
- Statistical data visualization
- Correlation and relationship analysis
- Distribution analysis
- Categorical data visualization
- Creating publication-quality statistical graphics

### Common Operations
```python
import seaborn as sns
sns.scatterplot(data=df, x='col1', y='col2', hue='category')
sns.heatmap(correlation_matrix)
sns.boxplot(data=df, x='category', y='value')
```

---

## 5. **SciPy**
**File:** `5_scipy_zero_to_hero.ipynb`

### Overview
SciPy is a collection of mathematical algorithms and convenience functions built on NumPy. It provides advanced numerical methods and scientific computing tools.

### Key Features
- **Optimization**: Function minimization and root finding
- **Integration**: Numerical integration (ODE solvers)
- **Interpolation**: Curve fitting and interpolation techniques
- **Signal Processing**: Filtering, Fourier transforms, spectral analysis
- **Sparse Matrix**: Efficient sparse array operations
- **Statistics**: Advanced statistical functions and distributions
- **Linear Algebra**: Advanced matrix operations and decompositions

### Use Cases
- Advanced numerical computation
- Optimization problems
- Signal and image processing
- Interpolation and curve fitting
- Scientific computing
- Machine learning preprocessing

### Common Operations
```python
from scipy import optimize, stats
result = optimize.minimize(func, x0)
p_value = stats.t_test(sample1, sample2)
```

---

## 6. **StatsModels**
**File:** `6_stats_model_zero_to_hero.ipynb`

### Overview
StatsModels is a Python library for statistical modeling and hypothesis testing. It focuses on econometric and statistical modeling with comprehensive regression and time-series tools.

### Key Features
- **Regression Models**: OLS, WLS, GLS, logistic regression, etc.
- **Time Series Analysis**: ARIMA, SARIMAX, VAR, state-space models
- **Statistical Tests**: Hypothesis testing, goodness-of-fit tests
- **Formula API**: R-style formula notation for model specification
- **Mixed Effects Models**: Support for hierarchical and mixed-effects regression
- **Robust Statistics**: Methods resistant to outliers
- **Model Diagnostics**: Comprehensive tools for model evaluation and diagnostics

### Use Cases
- Statistical inference and hypothesis testing
- Regression modeling with detailed statistics
- Time series forecasting
- Econometric modeling
- Causal inference
- Model diagnostics and validation

### Common Operations
```python
import statsmodels.api as sm
from statsmodels.formula.api import ols

model = ols('y ~ x1 + x2', data=df).fit()
print(model.summary())
```

---

## Learning Path

### Beginner Level
1. Start with **NumPy** for array operations
2. Move to **Pandas** for data manipulation
3. Learn **Matplotlib** for basic visualization

### Intermediate Level
4. Master **Seaborn** for statistical visualization
5. Explore **SciPy** for scientific computing
6. Dive into **StatsModels** for statistical modeling

### Application
Combine all libraries for:
- Complete data science workflows
- End-to-end machine learning projects
- Statistical analysis pipelines
- Data-driven insights and reporting

---

## Installation

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels
```

Or using conda:
```bash
conda install pandas numpy matplotlib seaborn scipy statsmodels
```

---

## Quick Reference

| Library | Primary Use | Key Strength |
|---------|------------|--------------|
| **NumPy** | Numerical Computing | Fast array operations |
| **Pandas** | Data Manipulation | Intuitive data handling |
| **Matplotlib** | Visualization | Full plotting control |
| **Seaborn** | Statistical Visualization | Beautiful statistical plots |
| **SciPy** | Scientific Computing | Advanced numerical methods |
| **StatsModels** | Statistical Modeling | Comprehensive statistical inference |

---

## Resources

- [NumPy Documentation](https://numpy.org/doc/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [SciPy Documentation](https://docs.scipy.org/doc/scipy/)
- [StatsModels Documentation](https://www.statsmodels.org/stable/index.html)

---

**Last Updated:** January 4, 2026  
**Purpose:** Comprehensive guide to Python data science libraries
 
