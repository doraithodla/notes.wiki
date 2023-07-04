-  With the introduction of transformer models and embedding algorithms such as Doc2Vec, we can create sophisticated topic models that capture semantic similarities in word.

# How does Top2Vec work?

Top2Vec is an algorithm that detects topics present in the text and generates jointly embedded topic, document, and word vectors. At a high level, the algorithm performs the following steps to discover topics in a list of documents.

1.  **Generate embedding vectors for documents and words.**
2.  **Perform dimensionality reduction on the vectors using an algorithm such as UMAP.**
3.  **Cluster the vectors using a clustering algorithm such as HDBSCAN.**
4.  **Assign topics to each cluster.**

There are many algorithms for generating embedding vectors. Word2Vec and Doc2Vec are quite popular but in recent years, NLP developers and researchers have started using transformers to generate embedding vectors.

UMAP (Uniform Manifold Approximation and Projection) to generate lower-dimensional embedding vectors for each document.

HDBSCAN, a hierarchical density-based clustering algorithm, to find dense areas of documents. HDBSCAN is basically just an extension of the DBSCAN algorithm that converts it into a hierarchical clustering algorithm.
Note: We can use HDBSCAN to create a topic tree so that we can do the domain mapping. 

Questions

- What are universal sentence encoders?
