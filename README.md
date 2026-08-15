\# SMS Text Classifier



> Neural-network text classification for detecting spam SMS messages.



\## Overview



A machine learning project that classifies SMS messages as either `ham` or

`spam`.



\- \*\*Ham\*\* — a legitimate message

\- \*\*Spam\*\* — an unwanted or promotional message



The model is implemented with TensorFlow/Keras and uses text preprocessing

and neural-network classification.



\## Problem



Given an SMS message, predict whether it is:



```text

ham  → legitimate message

spam → unwanted message


The model also provides a probability indicating how likely the message is

to be spam.



Model Pipeline
SMS message

&#x20;    │

&#x20;    ▼

Text preprocessing

&#x20;    │

&#x20;    ▼

Text vectorization

&#x20;    │

&#x20;    ▼

Neural network

&#x20;    │

&#x20;    ▼

Spam probability

&#x20;    │

&#x20;    ▼

ham / spam


Prediction API

The notebook implements:
predict\_message(message)

Example:
predict\_message("Congratulations! You won a free prize!")


The function returns:
\[probability, "spam"]


or:
\[probability, "ham"]


where probability is a value between 0 and 1 representing the model's

estimated likelihood of spam.



Dataset

This project uses the SMS Spam Collection dataset provided through the

freeCodeCamp Machine Learning with Python curriculum.



The dataset is used by the notebook and is not committed to this repository.



Repository Structure
sms-text-classifier/

├── notebooks/

│   └── sms-text-classifier.ipynb

├── .gitignore

├── README.md

└── requirements.txt


Installation

Clone the repository:
git clone https://github.com/ravizsz/sms-text-classifier.git

cd sms-text-classifier


Install dependencies:
pip install -r requirements.txt


Usage

Open the notebook:
notebooks/sms-text-classifier.ipynb


The notebook can be executed using Jupyter Notebook or Google Colab.



Project Goal

The objective is to build a neural-network-based classifier capable of

distinguishing spam SMS messages from legitimate messages.



License

MIT

