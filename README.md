# 🎬 CinemaMatch Engine

A content-based recommendation system that suggests movies based on plot similarity, genres, and keywords using Natural Language Processing (NLP).

## How It Works

1. **Data Processing:** Cleans and processes metadata from 5,000+ movies.
2. **Vectorization:** Uses TF-IDF (Term Frequency-Inverse Document Frequency) to convert text to vectors.
3. **Similarity Calculation:** Computes Cosine Similarity matrix to find closest matches.

## Usage

Run the script and enter a movie title:

```bash
python recommender.py
```

## Example Output

Input: "Avatar"
Recommendation:

1. Apollo 18
2. The American
   ...
