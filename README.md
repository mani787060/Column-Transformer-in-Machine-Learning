# 🧩 Column Transformer in Machine Learning

A practical demonstration of **feature preprocessing with and without `ColumnTransformer`** using Scikit-learn.

This project explains how to handle numerical and categorical features in a structured Machine Learning workflow. It compares manual preprocessing with Scikit-learn's `ColumnTransformer`, showing how multiple transformations can be organized and applied together.

## 📌 Project Overview

Real-world datasets often contain different types of features. Numerical columns may require scaling, while categorical columns need encoding before they can be used by many Machine Learning algorithms.

Applying these transformations manually can make preprocessing repetitive and difficult to maintain.

Scikit-learn's `ColumnTransformer` solves this problem by allowing different preprocessing operations to be applied to selected columns within a single transformer.

This project uses the `covid_toy.csv` dataset to demonstrate these concepts.

## 🎯 Project Objectives

- Understand why feature preprocessing is important in Machine Learning.
- Learn how to preprocess numerical and categorical features.
- Compare manual preprocessing with `ColumnTransformer`.
- Understand the role of `StandardScaler` and `OneHotEncoder`.
- Learn how to combine transformations using Scikit-learn.
- Explore reusable preprocessing workflows using `Pipeline` and `make_column_transformer`.

## 🛠️ Concepts and Techniques Covered

| Concept | Purpose |
|---|---|
| `ColumnTransformer` | Applies different transformations to selected columns |
| `StandardScaler` | Standardizes numerical features |
| `OneHotEncoder` | Converts categorical features into numerical representations |
| `Pipeline` | Combines preprocessing and other ML steps into a workflow |
| `make_column_transformer` | Creates a column transformer using a convenient function |
| Feature preprocessing | Prepares raw features for Machine Learning |

## 📂 Repository Structure

```text
Column-Transformer-in-Machine-Learning/
│
├── Column-Transfer.ipynb
├── covid_toy.csv
└── README.md
```

## 📊 Dataset Information

**Dataset:** `covid_toy.csv`

The dataset contains numerical and categorical information used to demonstrate feature preprocessing.

### Features

**Numerical feature**
- `Age`

**Categorical features**
- `Gender`
- `Fever`
- `Cough`
- `City`

**Target column**
- `Has_Covid`

The dataset provides a simple example of why different feature types require different preprocessing techniques.

## ⚙️ Project Workflow

### 1. Understanding the Dataset

The first step is to inspect the dataset and identify its numerical and categorical columns.

This helps determine which preprocessing technique should be applied to each feature.

### 2. Preprocessing Without ColumnTransformer

In the manual approach, numerical and categorical columns are processed separately.

Typical operations include:

- Applying `StandardScaler` to numerical features.
- Applying `OneHotEncoder` to categorical features.
- Combining the transformed columns into a single dataset.

**Limitations of manual preprocessing:**

- Requires separate transformation steps.
- Can involve repetitive code.
- Makes larger preprocessing workflows harder to maintain.
- Requires additional care when combining transformed features.

### 3. Preprocessing With ColumnTransformer

`ColumnTransformer` allows different transformations to be assigned to different groups of columns.

For example:

- Numerical columns can be passed through `StandardScaler`.
- Categorical columns can be passed through `OneHotEncoder`.

The transformations are then applied together through a single preprocessing object.

**Advantages:**

- Organizes preprocessing in one place.
- Reduces repetitive code.
- Makes transformations easier to maintain.
- Integrates with Scikit-learn pipelines.
- Supports reusable Machine Learning workflows.

### 4. Understanding Pipeline Integration

A `Pipeline` can combine preprocessing operations with a Machine Learning estimator.

This is useful because the same preprocessing steps can be applied consistently during training and prediction.

It also helps reduce data leakage when transformations are fitted only on the training data and then applied to validation or test data.

## 💡 Why Use ColumnTransformer?

Consider a dataset containing age, gender, fever, and city.

These columns do not all have the same data type. Applying one preprocessing technique to every column would not be appropriate.

`ColumnTransformer` provides a structured way to:

- Select columns based on their data types or names.
- Apply suitable transformations to each group.
- Combine the transformed features.
- Integrate preprocessing with model training.

It is especially useful when working with datasets containing mixed numerical and categorical features.

## 📚 Key Learnings

After exploring this project, you should understand:

- Why preprocessing is necessary before model training.
- The difference between numerical and categorical features.
- How standardization works using `StandardScaler`.
- How categorical encoding works using `OneHotEncoder`.
- How to apply multiple transformations with `ColumnTransformer`.
- How `make_column_transformer` simplifies transformer creation.
- Why Scikit-learn pipelines are useful for organizing ML workflows.

## 💻 Technologies Used

- **Python** – Programming language
- **NumPy** – Numerical operations
- **Pandas** – Data manipulation and analysis
- **Scikit-learn** – Feature preprocessing and transformation
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Interactive experimentation

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/mani787060/Column-Transformer-in-Machine-Learning.git
```

### 2. Navigate to the Project Directory

```bash
cd Column-Transformer-in-Machine-Learning
```

### 3. Install Dependencies

```bash
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Column-Transfer.ipynb` and run the cells to explore the preprocessing workflow.

## 🔮 Further Exploration

Some useful directions for extending this project include:

- Experimenting with `MinMaxScaler` and other scaling techniques.
- Exploring `SimpleImputer` for handling missing values.
- Combining `ColumnTransformer` with classification algorithms.
- Building complete preprocessing and model-training pipelines.
- Comparing model performance with different preprocessing strategies.

## 🧠 Conclusion

This project demonstrates how Scikit-learn's `ColumnTransformer` can simplify preprocessing when a dataset contains different feature types.

While manual preprocessing helps build an understanding of individual transformations, `ColumnTransformer` provides a more organized and reusable approach.

Understanding this concept is an important step toward building clean, maintainable, and reliable Machine Learning pipelines.

---

**Author:** [Mani Ratan](https://github.com/mani787060)

**GitHub Repository:** [Column Transformer in Machine Learning](https://github.com/mani787060/Column-Transformer-in-Machine-Learning)
