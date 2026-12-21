# Python, Data Science & AI/ML

A notebook-based learning repository by **Hardik Jain**, documenting practical work in Python, data analysis, visualization, feature engineering and machine learning preprocessing.

The notebooks combine theory, Python implementations and worked examples. This is an evolving learning portfolio, not a production ML library.

## Notebook index

Read the sections in order for a foundation-to-preprocessing learning path, or use the links to revisit a specific topic.

### 1. Python and NumPy

Folder: [`01-Python-NumPy/`](01-Python-NumPy/)

- [NumPy practice](01-Python-NumPy/NumpyPrac.ipynb)
- [Tensors](01-Python-NumPy/Tensors.ipynb)

### 2. Pandas

Folder: [`02-Pandas/`](02-Pandas/)

- [Pandas Series](02-Pandas/PandasPracSeries.ipynb)
- [Pandas DataFrames](02-Pandas/PandasPracDataFrame.ipynb)
- [Pandas MultiIndex](02-Pandas/PandasMultIndexSeriesDf.ipynb)
- [Vectorized strings and time series](02-Pandas/Vectorized_String_and_time_series.ipynb)

### 3. Data visualization

Folder: [`03-Data-Visualization/`](03-Data-Visualization/)

- [Matplotlib](03-Data-Visualization/Matplotlib.ipynb)
- [Advanced Matplotlib](03-Data-Visualization/Advance_MatplotLib.ipynb)
- [Seaborn](03-Data-Visualization/Seaborn.ipynb)

### 4. Data collection and cleaning

Folder: [`04-Data-Collection-and-Cleaning/`](04-Data-Collection-and-Cleaning/)

- [Data gathering](04-Data-Collection-and-Cleaning/Data_Gathering.ipynb)
- [Data accessing](04-Data-Collection-and-Cleaning/Data_Accessing.ipynb)
- [Data cleaning](04-Data-Collection-and-Cleaning/Data_Cleaning.ipynb)
- [Fetching data from APIs](04-Data-Collection-and-Cleaning/Fetching_Data_From_API.ipynb)
- [Web scraping with Beautiful Soup](04-Data-Collection-and-Cleaning/WebScarpping_Using_BeautyfulSoup.ipynb)

### 5. EDA and feature engineering

Folder: [`05-EDA-and-Feature-Engineering/`](05-EDA-and-Feature-Engineering/)

- [Exploratory data analysis](05-EDA-and-Feature-Engineering/Exploratory_Data_Analysis.ipynb)
- [Feature engineering](05-EDA-and-Feature-Engineering/Feature_Engineering.ipynb)

### 6. Feature preprocessing

Folder: [`06-Feature-Preprocessing/`](06-Feature-Preprocessing/)

- [Feature scaling: normalization](06-Feature-Preprocessing/Feature_Scaling_Normalization.ipynb)
- [Feature scaling: standardization](06-Feature-Preprocessing/Feature_Scaling_Standardization.ipynb)
- [Ordinal and label encoding](06-Feature-Preprocessing/Ordinal_Encoding.ipynb)
- [ColumnTransformer](06-Feature-Preprocessing/Column_Transformer.ipynb)

## How to use this repository

1. Browse the notebook index above to find a topic.
2. Preview the notebook on GitHub, or open it in Google Colab or Jupyter.
3. Install the libraries required by the notebook and obtain any referenced dataset before running its cells.
4. Run cells in order in a fresh runtime to reproduce the workflow.

The notebooks may require packages such as NumPy, pandas, Matplotlib, seaborn, scikit-learn, requests and Beautiful Soup, depending on the topic. Use the imports in each notebook to identify its dependencies.

**Dataset and reproducibility note:** Dataset files are not currently bundled in this repository. Some notebooks use local CSV files, Colab-specific paths or external data sources; provide those inputs and adjust paths as needed. Existing embedded Colab badges may still reference the original root paths; use the index above to find the relocated notebooks. Saved outputs are retained as learning references, but they are not a guarantee that every notebook will run unchanged in a fresh environment.

## Learning roadmap

- **Covered in this repository:** NumPy, Pandas, visualization, data collection and cleaning, EDA, feature engineering, scaling, ordinal encoding and ColumnTransformer.
- **Next additions:** One-hot encoding, reusable ML pipelines, FunctionTransformer and other feature transformations.
- **Planned sections:** Machine learning algorithms, model evaluation, deep learning and applied projects.

New notebooks should be placed in the relevant numbered topic folder. Future stages can be added as `07-Machine-Learning/` and `08-Deep-Learning/` when they contain actual notebooks.

## Repository conventions

- Use descriptive notebook filenames and keep related notebooks together.
- Include Markdown explanations alongside practical implementations.
- Keep useful visual outputs; avoid committing unrelated temporary files or sensitive data.
- Document dataset sources and required dependencies when adding new examples.
- Keep generated model files and local environment configuration out of version control unless explicitly needed.

## Author

Hardik Jain · [GitHub](https://github.com/harry9855)
