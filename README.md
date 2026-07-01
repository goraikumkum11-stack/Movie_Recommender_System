# Movie Recommender System

This project is a content-based movie recommender system developed using Python and Streamlit. It recommends five movies similar to a user-selected movie by comparing movie features using cosine similarity. Movie posters are fetched dynamically using the TMDB API.

## Features

- Recommends five movies similar to a selected movie
- Displays movie posters using the TMDB API
- Interactive web interface built with Streamlit
- Content-based recommendation using cosine similarity
- Uses the TMDB 5000 Movies and Credits datasets

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Requests
- TMDB API

## Project Structure

```
Movie_Recommender_System/
│── app.py
│── movie_recommender_sys.ipynb
│── movies.pkl
│── movie_dict.pkl
│── tmdb_5000_movies.csv
│── tmdb_5000_credits.csv
│── requirements.txt
│── .gitignore
```

## Dataset

The project uses the TMDB 5000 Movies Dataset and the TMDB 5000 Credits Dataset for generating movie recommendations.

## Installation

Clone the repository:

```bash
git clone https://github.com/goraikumkum11-stack/Movie_Recommender_System.git
```

Move to the project directory:

```bash
cd Movie_Recommender_System
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

## Note

The file `similarity.pkl` is not included in this repository because it exceeds GitHub's file size limit. Generate it by running `movie_recommender_sys.ipynb` before launching the application.

## Author

Kumkum Gorai

GitHub: https://github.com/goraikumkum11-stack
