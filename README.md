# TF-IDF

This project presents a lightweight machine learning approach to detect AI-generated short answers. The system uses TF-IDF feature extraction combined with a Logistic Regression classifier to distinguish between human-written and AI-generated short texts (5–15 words).


AI responses were generated using the GPT-2 language model from the Hugging Face Transformers library. The model receives prompts such as “Explain this topic briefly:” and generates short responses.

To produce realistic samples
Text generation uses sampling parameters such as temperature and top-p to encourage diversity.
Generated responses are cleaned to remove prompt phrases and formatting artifacts.
A filtering function ensures that each generated sentence contains between 5 and 15 words, matching the length of typical short academic answers.
A total of 1000 AI-generated responses were collected.

Human responses were created using a collection of natural short sentences designed to resemble everyday student writing.

The generation process works as follows
A list of human sentence patterns is defined.
Sentences are randomly selected and slightly modified (for example by adding words such as today, yesterday, or punctuation).
Each sentence is filtered to ensure the 5–15 word length constraint.
This process generates 1000 human-written responses containing natural inconsistencies and informal language patterns.

Both AI and human responses are combined into a single dataset.

Each record contains
text – the short response
label – either AI or Human

The dataset is then shuffled randomly, saved as a CSV file, split into training (80%) and testing (20%) datasets.

Text data is converted into numerical features using TF-IDF (Term Frequency-Inverse Document Frequency).
Maximum features: 5000
English stopwords removed
Tokenization and normalization applied automatically by the vectorizer
TF-IDF allows the model to capture important lexical patterns that differentiate AI and human writing.

Then finaaly get the accuracy and the performance metrics.
