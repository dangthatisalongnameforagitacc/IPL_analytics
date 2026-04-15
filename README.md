# IPL Data Analysis

This is a complete Data Analytics project evaluating an Indian Premier League (IPL) dataset using Python. The objective is to clean raw match data and extract compelling, visual insights using the Pandas and Seaborn libraries.

## 🎯 Objectives
* Clean and preprocess the raw match dataset using **Pandas** (handling null values, dropping specific columns).
* Identify key trends in T20 match setups.
* Visualize the core takeaways beautifully using **Seaborn** and **Matplotlib**. 

## 📊 Insights Generated
1. **Toss Decisions:** Analyzing whether modern T20 teams prefer to bat or field after winning the toss.
2. **Most Successful Franchises:** Visualizing the historical leaderboard of IPL teams by total matches won across all seasons.
3. **Top Match Winners:** Highlighting the most impactful players who have claimed the highest number of "Player of the Match" awards.

## 🛠️ Technologies Used
* **Python 3**
* **Jupyter Notebook**
* **Pandas & NumPy** (Data manipulation)
* **Seaborn & Matplotlib** (Data visualization)

## 🚀 How to Run
1. Clone this repository to your local machine.
2. Download an IPL dataset from Kaggle (e.g. [IPL Complete Dataset](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)) and extract `matches.csv` into the project root directory. 
   *(Note: The notebook has a built-in synthetic realistic fallback generator and will still execute perfectly even if the dataset is missing!)*
3. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
4. Open the `IPL_Data_Analysis.ipynb` notebook and click **Run All** cells.
