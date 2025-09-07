# 🎬 Movie Recommendation System

This project is a **content-based movie recommendation system** built
with **Streamlit** and **The Movie Database (TMDB) API**.\
It recommends 5 similar movies based on a selected movie using cosine
similarity of movie metadata.

------------------------------------------------------------------------

## 📌 Features

✅ **Movie Dataset Preprocessing (Jupyter Notebook)**\
✅ **Cosine Similarity Model for Recommendations**\
✅ **Interactive Streamlit Web App**\
✅ **Live Poster Fetching via TMDB API**

------------------------------------------------------------------------

## 🗂️ Project Structure

    ├── notebook.ipynb         # Jupyter notebook for data preprocessing & similarity computation
    ├── movies_dict.pkl        # Pickled dictionary of cleaned movie data
    ├── similarity.pkl         # Pickled cosine similarity matrix
    ├── app.py                 # Streamlit app code
    └── README.md              # Project documentation

------------------------------------------------------------------------

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

``` bash
git clone https://github.com/Animish-Sharma/MovieRecommendationSystem.git
cd MovieRecommendationSystem
```

### 2️⃣ Install Dependencies

Make sure you have **Python 3.8+** and install the required libraries:

``` bash
pip install streamlit pandas requests
```

### 3️⃣ Get TMDB API Key

1.  Go to [TMDB Developer](https://www.themoviedb.org/settings/api).
2.  Generate a free API key.
3.  Replace `"Your API Key"` in `app.py` with your key:

``` python
api_key = "YOUR_ACTUAL_API_KEY"
```

------------------------------------------------------------------------

## 🧠 Data Preprocessing (notebook.ipynb)

The notebook performs the following steps:

1.  **Load Datasets** -- `tmdb_5000_movies.csv`, `tmdb_5000_credits.csv`
2.  **Merge Datasets** -- Join on `title` column
3.  **Data Cleaning** -- Drop null values, keep relevant columns
4.  **Feature Engineering** -- Combine `overview`, `genres`, `cast`,
    `crew` into a single text column
5.  **Text Vectorization** -- Use `CountVectorizer` to transform text
    into numerical vectors
6.  **Compute Similarity Matrix** -- Calculate cosine similarity between
    all movies
7.  **Save Artifacts** -- Export `movies_dict.pkl` and `similarity.pkl`
    for use in Streamlit

------------------------------------------------------------------------

## 🚀 Running the Streamlit App

Run the app locally:

``` bash
streamlit run app.py
```

Then open your browser at `http://localhost:8501`.

------------------------------------------------------------------------

## 🎥 Usage

1.  Select a movie from the dropdown list.
2.  Click **Show Recommendation**.
3.  View 5 recommended movies along with their posters.

------------------------------------------------------------------------

## 📸 Example Output

  -----------------------------------------------------------------------
  Selected Movie                     Recommendations
  ---------------------------------- ------------------------------------
  **Inception**                      Interstellar, The Dark Knight,
                                     Shutter Island, The Prestige,
                                     Memento

  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📦 Dependencies

-   **Streamlit** -- Web framework for ML apps\
-   **Pandas** -- Data manipulation\
-   **Scikit-learn** -- Vectorization & similarity computation\
-   **Requests** -- API calls to TMDB

------------------------------------------------------------------------

## 📝 Notes

-   The app uses **content-based filtering** (no collaborative
    filtering).
-   Ensure you have internet access to fetch posters.
-   If the API key is invalid, poster fetching will fail but
    recommendations will still work.
