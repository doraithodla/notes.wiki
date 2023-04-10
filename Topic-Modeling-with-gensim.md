Gensim is a Python library for topic modeling and similarity retrieval in large corpus. It can handle large text collections and it is designed to be scalable and efficient.

Here's a simple code example for topic modeling with gensim (using Pyskills/ChatGPT)

```
import gensim
from gensim import corpora
from pprint import pprint

# Sample documents
doc1 = 'apple banana fruit'
doc2 = 'orange fruit'
doc3 = 'juice apple orange'

# Tokenize the documents
tokens = [doc.split() for doc in [doc1, doc2, doc3]]

# Create the dictionary
lda_dictionary = corpora.Dictionary(tokens)

# Create the corpus
corpus = [lda_dictionary.doc2bow(doc) for doc in tokens]

# Train the LDA model
lda_model = gensim.models.ldamodel.LdaModel(corpus=corpus, id2word=lda_dictionary, num_topics=2, passes=10)

# Print the topics and their top 3 keywords
pprint(lda_model.show_topics(num_topics=2, num_words=3))
```

In this code, we have sample documents that we want to analyze for their topics. We first tokenize the documents into a list of words. We then create a dictionary of words from the token lists, which assigns a unique integer id to each unique token.

We convert our tokenized corpus into a document-term matrix, which represents the frequency of each word in each document. We then train the LDA model using the document-term matrix.

Finally, we print the top three most probable keywords for each of the two topics identified by the LDA model.
10 Apr, 7:14 am

Various tools used for topic modeling

There are many libraries that can be used for Topic Modeling in Python. Here are some of the most popular ones:

1. Gensim
2. PyCaret
3. NLTK
4. Scikit-learn

All of these libraries have their own unique features and are widely used for different applications. However, Gensim is one of the most popular libraries for Topic Modeling due to its efficient implementation of LDA (Latent Dirichlet Allocation) and other algorithms.

Latent Dirichlet Allocation (LDA)

[[Alternatives to LDA]]
