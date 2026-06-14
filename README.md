# Medicine Product Matching System

This project focuses on building an intelligent **medicine product matching system** to automatically match seller-listed medicine names with standardized products and their corresponding SKUs from a master database.

The system applies a complete **Natural Language Processing (NLP) preprocessing pipeline** for both **Arabic and English** product names. The preprocessing stage includes text cleaning, punctuation and diacritics removal, stopword filtering, spacing normalization, synonym normalization, language detection, lemmatization, and conversion of Arabic numerals into a unified representation.

After preprocessing, the project performs **text vectorization using TF-IDF** to transform medicine names into numerical representations. Product matching is then achieved through **Cosine Similarity**, where each seller product is compared against the master product catalog and assigned the most similar SKU and product name.

Additionally, the project explores a **supervised learning approach** by training a **Logistic Regression classifier** to predict product SKUs directly from preprocessed medicine names and evaluate classification performance.

The project demonstrates practical applications of **text preprocessing, feature extraction, similarity-based matching, multilingual NLP, and machine learning techniques** for solving real-world product matching and normalization problems.
