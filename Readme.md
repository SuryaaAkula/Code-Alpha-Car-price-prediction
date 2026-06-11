*# Car Price Prediction using Machine Learning*



*## 📌 Project Overview*



*This project aims to predict the selling price of used cars using Machine Learning techniques. The model is trained on historical car data containing features such as present price, kilometers driven, fuel type, transmission type, ownership history, and vehicle age.*



*The objective is to build a regression model that can accurately estimate a car's resale value based on its characteristics.*



*---*



*## 🎯 Objectives*



*- Analyze car price data.*

*- Perform data preprocessing and feature engineering.*

*- Visualize relationships between features and selling price.*

*- Train a Machine Learning model for price prediction.*

*- Evaluate model performance using regression metrics.*



*---*



*## 📊 Dataset Information*



*The dataset contains information about used cars and includes the following features:*



*| Feature | Description |*

*|-----------|-------------|*

*| Car\_Name | Name of the car |*

*| Year | Manufacturing year |*

*| Selling\_Price | Selling price of the car (Target Variable) |*

*| Present\_Price | Current ex-showroom price |*

*| Driven\_kms | Distance driven in kilometers |*

*| Fuel\_Type | Petrol, Diesel, or CNG |*

*| Selling\_type | Dealer or Individual |*

*| Transmission | Manual or Automatic |*

*| Owner | Number of previous owners |*



*Dataset Size:*

*- Records: 301*

*- Features: 9*



*---*



*## 🛠️ Technologies Used*



*- Python*

*- Pandas*

*- NumPy*

*- Matplotlib*

*- Seaborn*

*- Scikit-learn*

*- Jupyter Notebook*



*---*



*## 🔍 Exploratory Data Analysis (EDA)*



*The following analyses were performed:*



*- Dataset inspection*

*- Missing value analysis*

*- Correlation heatmap*

*- Selling price distribution*

*- Fuel Type vs Selling Price*

*- Transmission vs Selling Price*



*### Visualizations*



*- Correlation Matrix*

*- Histogram of Selling Price*

*- Fuel Type Box Plot*

*- Transmission Box Plot*

*- Actual vs Predicted Price Plot*

*- Feature Importance Plot*



*---*



*## ⚙️ Feature Engineering*



*A new feature called \*\*Car\_Age\*\* was created using:*



*```python*

*Car\_Age = Current\_Year - Year*

*```*



*The following columns were removed:*



*- Car\_Name*

*- Year*

*- Current\_Year*



*---*



*## 🤖 Machine Learning Model*



*### Algorithm Used*



*Random Forest Regressor*



*### Data Splitting*



*- Training Data: 80%*

*- Testing Data: 20%*



*```python*

*train\_test\_split(*

&#x20;   *X,*

&#x20;   *y,*

&#x20;   *test\_size=0.2,*

&#x20;   *random\_state=42*

*)*

*```*



*---*



*## 📈 Model Performance*



*Evaluation Metrics:*



*| Metric | Value |*

*|----------|---------|*

*| MAE | 0.6369 |*

*| RMSE | 0.9664 |*

*| R² Score | 0.9595 |*



*### Interpretation*



*- The model explains approximately \*\*95.95%\*\* of the variance in car prices.*

*- Low MAE and RMSE indicate accurate predictions.*

*- Random Forest performed exceptionally well for this dataset.*



*---*



*## 📌 Key Findings*



*- Present Price is the most influential feature in determining resale value.*

*- Older vehicles generally have lower selling prices.*

*- Automatic transmission vehicles tend to have higher resale values.*

*- Cars with lower mileage often sell at better prices.*



*---*



*## 📷 Results*



*### Actual vs Predicted Prices*



*The predicted prices closely match the actual selling prices, indicating strong model performance.*



*### Feature Importance*



*Top influential features:*



*1. Present\_Price*

*2. Car\_Age*

*3. Driven\_kms*

*4. Transmission*

*5. Fuel\_Type*



*---*



*## 🚀 Future Improvements*



*- Hyperparameter tuning using GridSearchCV.*

*- Deploy the model using Flask or Streamlit.*

*- Use larger datasets for improved generalization.*

*- Compare multiple regression algorithms.*



*---*



*## 📂 Project Structure*



*```text*

*CodeAlpha\_CarPricePrediction*

*│*

*├── car data.csv*

*├── Car\_Price\_Prediction\_CodeAlpha.ipynb*

*├── README.md*

*└── images*

*```*



*---*



*## 🎓 Internship Task*



*This project was completed as part of the \*\*CodeAlpha Data Science Internship Program\*\*.*



*Task:*

*\*\*Car Price Prediction with Machine Learning\*\**



*---*



*## 👨‍💻 Author*



*\*\*Akula Surya Tej\*\**



*B.Tech CSE (Data Science)*



*Vardhaman College of Engineering*



*GitHub: https://github.com/SuryaaAkula*



*---*

"# Code-Alpha-Car-price-prediction" 
