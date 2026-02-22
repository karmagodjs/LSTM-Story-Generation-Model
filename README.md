# LSTM-Story-Generation-Model

This project implements a text generation model using Long Short-Term Memory (LSTM) networks. The model is trained on a collection of classic short stories by Oscar Wilde (including The Happy Prince, The Nightingale and the Rose, and The Selfish Giant) to learn linguistic patterns and generate text in a similar literary style.

🚀 Project Overview
The core of this project is a Many-to-One sequence prediction task. Given a sequence of words (a phrase), the model predicts the most likely next word in the sequence. By looping this process, the model can generate entire sentences or paragraphs of "new" stories.

🛠️ Features
- Text Preprocessing: Tokenization and sequence padding using TensorFlow's Keras API.
- Custom Dataset: A curated text corpus of classic fairy tales used for specialized training.
- Deep Learning Architecture: Utilizes an Embedding layer followed by LSTM layers to capture long-range dependencies in text.
- Inference Pipeline: A script to provide a "seed" sentence and generate a specified number of subsequent words.

📋 Requirements
- To run this notebook, you will need the following libraries:
- TensorFlow 2.x
- NumPy
- Google Colab (Recommended for GPU acceleration)

🏗️ Model Architecture
- The model follows this general structure:
- Embedding Layer: Converts word tokens into dense vectors of fixed size.
- LSTM Layer: Processes the sequences and maintains a "memory" of previous words.
- Dense (Output) Layer: A Softmax layer with a size equal to the total vocabulary, outputting the probability of the next word.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/LSTM_stori_model.ipynb)

📖 How to Use
1. Upload the Notebook: Open LSTM_stori_model.ipynb in Google Colab.
2. Enable GPU: Go to Edit > Notebook settings and select T4 GPU for faster training.
3. Run All Cells: The notebook will automatically:
   Load the story text.
   Tokenize the vocabulary (approx. 2,564 unique words).
   Train the LSTM model.
4. Generate Text: Use the prediction cell at the bottom to input your own prompt and see what the model writes!

📄 Dataset
The training data consists of several public domain stories:
Kaggle - https://www.kaggle.com/datasets/edenbd/children-stories-text-corpus
1. The Happy Prince
2. The Nightingale and the Rose
3. The Selfish Giant
4. The Devoted Friend
5. The Remarkable Rocket
6. The Emperor's New Clothes (Hans Christian Andersen)
