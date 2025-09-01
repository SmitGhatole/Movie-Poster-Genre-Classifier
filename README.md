Movie Poster Genre Classifier using CNNs
This project implements a multi-label image classification system using Convolutional Neural Networks (CNNs) to predict movie genres from poster images. Since movies can belong to multiple genres simultaneously, this is formulated as a multi-label classification problem.

📋 Project Overview
Movie posters contain visual elements like color schemes, facial expressions, and scene compositions that humans intuitively associate with specific genres. This project explores whether machine learning algorithms can learn these visual patterns to automatically predict genres from poster images alone.

The implementation uses Keras with TensorFlow backend and explores both custom CNN architectures and fine-tuned pre-trained models (VGG16).

🎬 Sample Predictions
https://github.com/d-misra/Multi-label-movie-poster-genre-classification/blob/master/Images/Demo.png


🛠️ Requirements
Keras (with TensorFlow backend)

pandas

matplotlib

numpy

OpenCV (cv2)

📊 Dataset
The project uses the Movie Genre from its Poster dataset from Kaggle(https://www.kaggle.com/datasets/neha1703/movie-genre-from-its-poster), which contains:

MovieGenre.csv: IMDB ID, title, IMDB score, genres, and poster download links

40,108 movie posters originally available

Data Preparation Steps
Downloading posters using urllib.request.urlopen()

Data cleaning:

Removing rows with null values

Removing corrupt or bad images

Removing duplicate entries (by IMDB ID)

Removing rows with broken download links

Multi-hot encoding of the 28 unique genres using custom transformation

Data partitioning:

Training set: 25,842 images

Validation set: 9,967 images

Test set: 1,108 images
