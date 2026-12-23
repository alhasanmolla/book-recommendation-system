# Book Recommendation System

A Flask web application that combines user authentication and book discovery. It displays the 50 most popular books and generates personalized-style recommendations with item-based cosine similarity.

**Live demo:** https://alhasanmolla.github.io/book-recommendation-system/

## Features

- User registration and login with bcrypt password hashing
- Email-based duplicate account validation
- Session-based authentication
- Top 50 books ranked by average rating and number of ratings
- Book recommendations based on cosine similarity
- Contact form for user messages
- Responsive Bootstrap-based pages
- Precomputed pickle datasets for fast in-app recommendations

## How It Works

The recommendation pipeline is implemented in `book-recommender-system.ipynb`:

1. Load the Books, Users, and Ratings datasets.
2. Merge ratings with book metadata.
3. Count ratings and calculate average ratings for each book.
4. Keep books with at least 250 ratings and select the top 50 by average rating.
5. Filter to users who rated more than 200 books and books with at least 50 ratings.
6. Build a title-to-user ratings pivot table.
7. Fill missing ratings with zero and calculate cosine similarity between books.
8. When a title is submitted, return the nine most similar books.

The web application loads the precomputed similarity matrix and DataFrames from files in `templates/`:

- `popular (3).pkl`
- `pt.pkl`
- `books (1).pkl`
- `similarity_scores.pkl`

## Application Routes

| Route | Methods | Description |
| --- | --- | --- |
| `/` | `GET` | Landing page |
| `/register` | `GET`, `POST` | Create an account |
| `/login` | `GET`, `POST` | Authenticate and start a session |
| `/index` | `GET` | Display the top 50 books |
| `/recommend` | `GET` | Recommendation search page |
| `/recommend_books` | `POST` | Generate similar-book recommendations |
| `/contact` | `GET`, `POST` | Submit a contact message |
| `/thank_you` | `GET` | Display contact submission confirmation |

## Technology Stack

- Python
- Flask
- Flask-SQLAlchemy
- MySQL and mysqlclient
- bcrypt
- NumPy
- pandas
- scikit-learn
- Jinja2
- HTML, CSS, and Bootstrap

## Project Structure

```text
.
|-- apps.py                              # Flask application and routes
|-- book-recommender-system.ipynb       # Data processing and recommendation pipeline
|-- instance/database.db                 # SQLite database file
|-- requirements.txt                     # Python dependencies
|-- static/                              # Screenshots and static assets
|-- templates/
|   |-- *.html                           # Application pages
|   |-- *.pkl                            # Precomputed recommendation data
|-- README.md
```

## Local Setup

### 1. Prerequisites

- Python 3.8 or later
- pip
- MySQL Server

### 2. Clone the Repository

```bash
git clone https://github.com/alhasanmolla/book-recommendation-system.git
cd book-recommendation-system
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

The checked-in requirements file is UTF-16 encoded and contains a broad environment snapshot. For a minimal installation, the main packages required by the application are Flask, Flask-SQLAlchemy, mysqlclient, bcrypt, NumPy, pandas, and scikit-learn.

### 5. Configure MySQL

Create a database named `mydatabase` and update `apps.py` if needed:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql://root:@localhost/mydatabase'
```

The application creates the `Mydatabase` and `Contact` tables automatically.

### 6. Run the Application

```bash
python apps.py
```

Open http://127.0.0.1:2020/.

## Screenshots

### Landing Page
![Landing page](static/Screenshot%202024-05-29%20234932.png)

### Login
![Login page](static/Screenshot%202024-05-29%20235029.png)

### Registration
![Registration page](static/Screenshot%202024-05-29%20235139.png)

### Top Books
![Top books page](static/Screenshot%202024-05-29%20235231.png)

### Recommendations
![Recommendations page](static/Screenshot%202024-05-29%20235320.png)

### Contact
![Contact page](static/Screenshot%202024-05-29%20235346.png)

## Dataset and Recommendation Notes

The notebook references `books.csv`, `users.csv`, and `ratings.csv`, but those raw CSV files are not currently included in this repository. The model uses the existing serialized pickle files, so retraining requires obtaining the datasets and running the notebook.

The similarity model returns book-title matches from the pivot table and does not account for signed-in user history. Recommendations are therefore content-independent, item-similarity results rather than a fully personalized user-based recommender.

## Current Limitations

- The app currently uses a fixed MySQL connection and default Flask secret key.
- A `/logout` route is not implemented, although the UI contains logout links.
- `/index` does not explicitly redirect unauthenticated users to `/login`.
- The raw CSV datasets are not included.
- The requirements file should be cleaned and the encoding standardized to UTF-8.
- Production deployment settings, tests, and environment-variable configuration are not included.

## Author

Created by [Al Hasan Molla](https://github.com/alhasanmolla).
