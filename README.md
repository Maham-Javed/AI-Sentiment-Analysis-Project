# 1. Introduction
With the rapid growth of social media platforms, vast amounts of user-generated textual data are produced daily. Analyzing public sentiment from such data has become increasingly valuable for businesses, researchers, and policymakers. **Sentiment analysis**, a subfield of natural language processing (NLP), focuses on determining the emotional tone behind text, typically classifying it as positive, negative, or neutral.
This project implements a **machine learning–based sentiment analysis system** that classifies tweets as **positive** or **negative** using the **Sentiment140 dataset**. The system leverages text preprocessing techniques, **TF-IDF feature extraction,** and **logistic regression** to build an efficient and reusable sentiment classification model.

# 2. Problem Statement
Manually analyzing sentiment from millions of tweets is impractical due to the volume, velocity, and unstructured nature of text data. The goal of this project is to:
* Automatically classify tweets into **positive** or **negative** sentiment.
* Build a reusable trained model that avoids repeated preprocessing.
* Achieve high classification accuracy using classical machine learning techniques.

# 3. Dataset Description
The project uses the **Sentiment140 dataset**, which contains **1.6 million tweets** labeled for sentiment.
### Dataset Attributes
``` 
| Column Name       | Description                                   |
|-------------------|-----------------------------------------------|
| target            | Sentiment label (0 = Negative | 4 = Positive) |
| ids               | Tweet ID                                      |
| date              | Timestamp                                     |
| flag              | Query flag                                    |
| user              | Twitter username                              |
| text              | Tweet content                                 |
```
For model simplicity:
* Sentiment label **4** was converted to **1** (positive).
* Sentiment label **0** remained **0** (negative).
This transforms the task into a **binary classification problem**.

# 4. Tools and Technologies Used
* **Programming Language:** Python
* **Development Environment:** Google Colab
* **Libraries:**
  * NumPy, Pandas – data handling
  * NLTK – text preprocessing (stopwords, stemming)
  * Scikit-learn – feature extraction, model training, evaluation
  * Pickle – model serialization
* **Dataset Source:** Kaggle (Sentiment140)

# 5. Data Preprocessing
Raw Twitter data contains noise such as URLs, symbols, numbers, and stopwords. Effective preprocessing is critical for accurate sentiment classification.
### Preprocessing Steps
**1.Text Cleaning**
  * Removed non-alphabetic characters using regular expressions.
  * Converted text to lowercase.
  
**2.Tokenization**
  * Split text into individual words.
  
**3.Stopword Removal**
  * Eliminated common English stopwords (e.g., is, the, and).
  
**4.Stemming**
  * Reduced words to their root form using **Porter Stemmer**
    * Example: “running” → “run”
  
**5.Final Clean Text**
  * Rejoined processed words into a cleaned sentence.

A new column, stemmed_content, was created to store processed text.


# 6. Feature Extraction
Machine learning models require numerical input. Therefore, textual data was converted into numerical vectors using: 
### TF-IDF Vectorization
* **TF (Term Frequency):** Measures how often a word appears in a document.
* **IDF (Inverse Document Frequency):** Reduces the weight of common words across documents.

This approach highlights important sentiment-bearing words while minimizing noise.

# 7. Model Selection
### Logistic Regression
Logistic regression was selected because:
  * It performs well on **binary classification problems.**
  * It is computationally efficient for large datasets.
  * It provides stable and interpretable results for text classification tasks.

 Model configuration:
  * max_iter = 1000 to ensure convergence on large data.

# 8. Model Training and Evaluation
### Train-Test Split
* **80% Training Data**
* **20% Testing Data**
* Stratified sampling was used to maintain sentiment balance.

### Evaluation Metric
  * **Accuracy Score**
### Results
| Dataset                | Accuracy                       |
|------------------------|--------------------------------|
| Training Set           | High accuracy (≈ 80%+)         |
| Test Set               | Comparable accuracy            |

The close alignment between training and test accuracy suggests that the model does not significantly overfit the data. 

# 10.  Model Persistence
To avoid repeated preprocessing and retraining:
  * The trained logistic regression model was saved using **Pickle**.
  * The saved model can be reloaded and used directly for prediction.

This significantly improves efficiency for real-world deployment.

# 11.  Prediction on New Data
The saved model was tested on unseen tweet data: 
  * Input text is transformed using the same TF-IDF vectorizer.
  * The model predicts sentiment as
    * **0 → Negative Tweet**
    * **1 → Positive Tweet**

This confirms the model’s ability to perform real-time sentiment classification.


# 12.  Applications of the System
  * Social media monitoring
  * Brand reputation analysis
  * Customer feedback analysis
  * Political opinion mining
  * Market research and trend analysis

# 13.  Limitations
  * Does not handle sarcasm or context-aware sentiment.
  * Binary classification only (neutral sentiment not included).
  * Performance may degrade on tweets with heavy slang or emojis.
  * Classical ML approach compared to modern deep learning models.

# 14.  Future Enhancements
  * Add **neutral sentiment** classification.
  * Use **word embeddings** (Word2Vec, GloVe).
  * Implement **deep learning models** (LSTM, BERT).
  * Include emoji and hashtag sentiment handling.
  * Deploy as a **web- or API-based application**.

# 15.  Conclusion
This project successfully demonstrates the implementation of an **AI-based sentiment analysis system** using natural language processing and machine learning techniques. By applying systematic text preprocessing, TF-IDF feature extraction, and logistic regression, the model achieves reliable performance on large-scale Twitter data. The ability to save and reuse the trained model makes the system efficient and practical for real-world use.
Overall, the project provides a strong foundation in **text classification, NLP pipelines, and applied machine learning**, making it a valuable academic and practical contribution.