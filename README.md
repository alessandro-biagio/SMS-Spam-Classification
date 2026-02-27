📩 SMS Spam Classification – MLDM Project

  📌 Project Description
  
    This project addresses the problem of automatic SMS spam classification using Machine Learning techniques.
    
    The dataset used is the well-known SMS Spam Collection Dataset, which contains messages labeled as:
      ham → legitimate messages
      spam → unwanted messages
    
    The objective is to build a model capable of automatically distinguishing between spam and non-spam messages, while addressing real-world challenges such as:
    Class imbalance
    Presence of duplicate messages
    Natural language preprocessing
    
    This project was developed as part of the Machine Learning and Data Mining (MLDM) course.
  
  📊 Dataset
  
    The dataset contains:
      label → message label (ham/spam)
      message → SMS text content
    
    During the preliminary analysis, the following aspects were examined:
      Dataset size
      Absence of missing values
      Presence of duplicate entries
      Class distribution (dataset imbalanced toward the ham class)
  
  🔍 Exploratory Data Analysis (EDA)
  
    The exploratory analysis includes:
    
      Study of class distribution
      Analysis of message length
      Duplicate analysis
      Dataset profiling
      Statistical visualizations
  
  🧹 Preprocessing
  
    The main preprocessing steps include:
    Text cleaning and normalization
    Tokenization
    Removal of non-informative elements
    Conversion of text into numerical format (Bag of Words / TF-IDF)
  
  🤖 Machine Learning Models
  
    Several classification models were trained and evaluated to compare their performance.
    
      Evaluation metrics used:
      Accuracy
      Precision
      Recall
      F1-score
  
  ⚙️ Technologies Used
  
    Python
    Pandas
    NumPy
    Scikit-learn
    Matplotlib
    Jupyter Notebook
  
  ▶️ Project Execution
  
    The notebook can be executed in any environment compatible with Jupyter Notebook, including:
      Jupyter Notebook / JupyterLab
      VS Code
      Google Colab
  
  🔹 Running on Google Colab
  
    The notebook is compatible with Google Colab, which already includes the main Machine Learning libraries.
    
    To run the project:
      Open Google Colab
      Upload the .ipynb file
      Execute the cells in order

👤 Author
Project developed for the Machine Learning and Data Mining (MLDM) course.
