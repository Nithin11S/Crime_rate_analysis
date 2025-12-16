# Crime Rate Analysis - India

A comprehensive data analysis and machine learning project that analyzes crime rates against women across different states and union territories in India from 2001 to 2012. The project includes exploratory data analysis, data visualization, and predictive modeling using linear regression.

## 📊 Project Overview

This project performs an in-depth analysis of crime data against women in India, covering:
- **Time Period**: 2001-2012
- **Geographic Coverage**: All Indian states and union territories
- **Crime Categories**: Rape, Kidnapping & Abduction, Dowry Death, Assault, Cruelty by Husband/Relatives, and more
- **Analysis Type**: Exploratory Data Analysis (EDA), Statistical Analysis, and Predictive Modeling

## 🎯 Features

- **Data Exploration**: Comprehensive analysis of crime patterns across states and crime types
- **Data Visualization**: 
  - Line plots showing crime trends over years
  - Bar charts for state-wise and crime-type-wise comparisons
  - Pie charts for crime distribution
- **Machine Learning**: 
  - Linear regression model for predicting crime rates
  - Future crime rate predictions (2013-2017)
  - Model evaluation metrics (MSE, R² Score)
- **Statistical Analysis**: Grouped analysis by state, crime type, and year

## 📁 Dataset

The dataset (`Crime_data.csv`) contains:
- **324 rows** of crime records
- **14 columns**: State/UT, Crime Head, and yearly data from 2001-2012
- **Crime Categories**:
  - RAPE
  - KIDNAPPING & ABDUCTION
  - DOWRY DEATH
  - ASSAULT ON WOMEN WITH INTENT TO OUTRAGE HER MODESTY
  - CRUELTY BY HUSBAND OR RELATIVES
  - IMMORAL TRAFFIC (PREVENTION) ACT
  - INDECENT REPRESENTATION OF WOMEN (PREVENTION) ACT
  - INSULT TO THE MODESTY OF WOMEN
  - TOTAL CRIMES AGAINST WOMEN

## 🚀 Installation

### Prerequisites

- Python 3.7 or higher
- Jupyter Notebook or JupyterLab
- pip package manager

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Nithin11S/Crime_rate_analysis.git
   cd Crime_rate_analysis
   ```

2. **Install required packages**
   
   The notebook includes an automated setup cell that will install all dependencies. Alternatively, you can install manually:
   
   ```bash
   pip install numpy pandas scipy scikit-learn matplotlib seaborn jupyter
   ```

## 📖 Usage

### Running the Notebook

1. **Open Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

2. **Open `Main_Code.ipynb`**

3. **Run all cells**:
   - **Cell 0**: Installs/updates required packages (restart kernel after this cell)
   - **Cell 1**: Imports necessary libraries
   - **Cell 2-15**: Data loading and exploratory analysis
   - **Cell 16-17**: Data visualization
   - **Cell 18-25**: Machine learning model training and evaluation
   - **Cell 26**: Future crime rate predictions

### Important Notes

- ⚠️ **After running Cell 0, restart the kernel** before proceeding (as indicated in the output)
- The notebook will automatically reinstall packages to ensure compatibility
- All visualizations will be displayed inline in the notebook

## 🔄 Workflow

### 1. Data Preparation
- Load crime data from CSV file
- Data cleaning and preprocessing
- Check for missing values and data types

### 2. Exploratory Data Analysis
- **Data Overview**: Shape, info, descriptive statistics
- **Grouped Analysis**: 
  - Total crimes by state/UT
  - Total crimes by crime head
  - Total crimes by year

### 3. Data Visualization
- **Temporal Analysis**: Line plot showing crime trends from 2001-2012
- **Geographic Analysis**: Bar chart comparing crimes across states/UTs
- **Crime Type Analysis**: Bar and pie charts showing distribution of crime types

### 4. Machine Learning
- **Data Transformation**: 
  - Melt data for long format
  - One-hot encoding for categorical variables
- **Model Training**: 
  - Split data (80% train, 20% test)
  - Train Linear Regression model
- **Model Evaluation**: 
  - Mean Squared Error (MSE)
  - R² Score (Coefficient of Determination)
- **Predictions**: 
  - Predict future crime rates for specific states and crime types
  - Visualize historical vs predicted trends

## 📈 Results

### Model Performance
- **Mean Squared Error (MSE)**: 16,351,826.30
- **R² Score**: 0.7887 (78.87% variance explained)

### Key Insights
- The model achieves good predictive performance with an R² score of ~79%
- Crime trends can be effectively predicted using linear regression
- State and crime type are significant factors in crime rate prediction

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries**:
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computing
  - `matplotlib` - Data visualization
  - `seaborn` - Statistical data visualization
  - `scikit-learn` - Machine learning algorithms
  - `scipy` - Scientific computing

## 📂 Project Structure

```
Crime_rate_analysis/
│
├── Main_Code.ipynb          # Main analysis notebook
├── Crime_data.csv            # Crime dataset (2001-2012)
├── .gitignore               # Git ignore file
└── README.md                # Project documentation
```

## 📊 Visualizations Generated

1. **Total Crimes by Year**: Line plot showing overall crime trends
2. **Total Crimes by State/UT**: Bar chart comparing states
3. **Total Crimes by Crime Head**: Bar chart and pie chart showing crime type distribution
4. **Historical vs Predicted Crime Rates**: Line plot with predictions for future years

## 🔍 Analysis Highlights

- **Temporal Trends**: Analysis of how crime rates have changed over the years
- **Geographic Patterns**: Comparison of crime rates across different states
- **Crime Type Distribution**: Understanding which types of crimes are most prevalent
- **Predictive Modeling**: Forecasting future crime rates based on historical data

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📝 License

This project is open source and available for educational and research purposes.

## 👤 Author

**Nithin11S**
- GitHub: [@Nithin11S](https://github.com/Nithin11S)

## 🙏 Acknowledgments

- Data source: Crime statistics from India (2001-2012)
- Libraries and frameworks used in this project
- Open source community for tools and resources

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Note**: This project is for educational and analytical purposes. The predictions are based on historical data and should be interpreted with caution.

