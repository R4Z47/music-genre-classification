# Music Genre Classification Using Machine Learning

## Overview
This project builds two machine learning classifiers to predict music genre
from Spotify audio features. The models compared are a Random Forest and
a Support Vector Machine (SVM) with an RBF kernel, trained on 10,000 tracks
across 10 genres.

## Dataset
Spotify Tracks Dataset from Kaggle — 114,000 tracks, filtered to 10 genres
with 1,000 tracks each (perfectly balanced).
Source: https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset

## Genres Classified
Classical, Country, EDM, Hip-Hop, Jazz, Latin, Metal, Pop, R&B, Rock

## Features Used
Danceability, Energy, Loudness, Speechiness, Acousticness,
Instrumentalness, Valence, Tempo

## Results
| Model         | Test Accuracy | CV Accuracy |
|---------------|---------------|-------------|
| Random Forest | 62.90%        | 46.84%      |
| SVM (RBF)     | 49.40%        | 44.21%      |

## Key Findings
- Classical and Metal were easiest to classify due to distinct audio profiles
- Pop was hardest — no consistent audio signature across tracks
- Acousticness was the most important feature per Random Forest importance scores

## Tools Used
Python, scikit-learn, pandas, numpy, matplotlib, seaborn
Google Colab

## Files
- `music_genre_classification.ipynb` — full notebook with code and outputs
