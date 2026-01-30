# End-to-End Movie Recommendation System

NLP based Content-Based Recommender using TF-IDF & FastAPI

This project is an end-to-end content-based movie recommendation system built using Natural Language Processing (NLP) and TF-IDF vectorization, and deployed as a REST API using FastAPI.

The system recommends movies based on textual similarity of movie descriptions (metadata) instead of user ratings.

## Features
	•	Content-based recommendation system
	•	NLP preprocessing on movie metadata
	•	TF-IDF based feature extraction
	•	Cosine similarity for recommendations
	•	FastAPI based backend API
	•	Ready-to-use REST endpoint
	•	Lightweight and fast inference using pre-saved models

## How It Works
	1.	Movie metadata is cleaned and combined into a single text feature.
	2.	TF-IDF is applied to convert text into numerical vectors.
	3.	Cosine similarity is computed between movies.
	4.	Given a movie title, the system returns the most similar movies.

##Tech Stack
	•	Python
	•	Pandas
	•	Scikit-learn
	•	NLP (text preprocessing)
	•	TF-IDF Vectorizer
	•	FastAPI
	•	Uvicorn
