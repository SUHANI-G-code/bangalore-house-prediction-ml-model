Bengaluru House Price Prediction Dashboard

A machine-learning web app that estimates the price of a home in Bengaluru from its location, area, bedrooms and bathrooms, and shows real similar listings to compare against.

Built with Python, Scikit-learn (Ridge Regression), Flask, HTML, CSS, JavaScript and Chart.js.

Project by students of Gautam Buddha University, Greater Noida.

Problem Statement

Home prices in Bengaluru vary a lot by location, size and number of rooms, and most people have no quick way to know what a fair price is. This project estimates a home's price from its details and compares it with real listings and the buyer's budget.

Features
Home: Bengaluru-themed landing page with live dataset stats.
Predict: enter location, area (sq ft), BHK, bathrooms and an optional budget to get:
the estimated price and a likely range
price per sq ft compared with the area median
where the home sits among similar homes (percentile)
real similar listings in the same area
other areas that fit the same budget
an illustration of what the flat could look like
Compare: compare up to 3 locations by median price, price per sq ft, BHK and area size.
Dashboard: market charts, priciest areas, price distribution, price by BHK and model accuracy.
Model Results

Ridge Regression, 80/20 train-test split (3,151 train / 788 test homes).

Model	R² (%)	MAE (lakh)	RMSE (lakh)	MAPE (%)
Linear	90.5	10.1	19.1	12.3
Lasso	89.5	12.4	20.1	16.5
Ridge	90.6	10.1	19.1	12.3

About 54% of test homes are predicted within ±10% of the real price and 82% within ±20%. Accuracy is lower for 1 BHK homes because the dataset has few of them.

Dataset after cleaning: 3,939 listings, 144 locations, median price ₹75 lakh.

Project Structure
bengaluru-house-price/
├── app.py                 # Flask server and API
├── Cleaned_data.csv       # cleaned dataset
├── EDA.ipynb              # data cleaning and exploration
├── Model.ipynb            # model training and comparison
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    ├── css/style.css
    ├── js/app.js
    └── img/               # optional real flat photos
Getting Started
Clone the repository
bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
Install the requirements
bash
pip install -r requirements.txt
Run the app
bash
python app.py
Open http://127.0.0.1:5000 in your browser.

The first run trains the Ridge model from Cleaned_data.csv and saves it as Ridge.pkl, so you do not need to run the notebooks first. The charts load Chart.js from a CDN, so an internet connection is needed.

Optional: real flat photos

Add images named villa-1.jpg, premium-1.jpg, apartment-1.jpg or studio-1.jpg (up to 3 per type, numbered 1 to 3) in static/img/. They replace the built-in illustrations on the Predict page.

API Endpoints
Method	Endpoint	Description
GET	/	Web app
GET	/api/stats	Dataset stats, charts data and model metrics
POST	/api/predict	Price estimate. JSON body: location, total_sqft, bhk, bath, optional budget (lakh)
GET	/api/compare	Compare locations. Query: loc (up to 3) and optional bhk
Tech Stack
Area	Tools
Language	Python
Data	Pandas, NumPy
Machine learning	Scikit-learn (Ridge Regression)
Backend	Flask
Frontend	HTML, CSS, JavaScript, Chart.js
Notebooks	Jupyter Notebook
Limitations and Future Work
Only four input features are used (location, area, BHK, bathrooms). Age, amenities and distance to metro are not included.
1 BHK and luxury homes (above ₹300 lakh) have few samples, so estimates are less reliable.
Future work: try Random Forest or Gradient Boosting, add more features and collect more listings.
Team
Suhani Gautam
Aditi Kumari
Kalhan Koul

Submitted to Faculty Alok Sharma, Gautam Buddha University.

Disclaimer

Estimates are based on past listing data and are for learning and reference only. They are not a formal property valuation.
