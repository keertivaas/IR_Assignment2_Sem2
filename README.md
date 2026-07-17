## Cross-Lingual Web Search Engine for the Medical Domain

A cross-lingual information retrieval (IR) and text mining system implemented in a Python notebook environment using scikit-learn, NLTK, and the Hugging Face `datasets` library. This mini search engine performs ranked retrieval over a domain-specific, parallel English-Hindi medical corpus, allowing users to enter queries in either language and retrieve relevant bilingual results.

---

### Key Features

* **Bilingual Medical Dataset Filtering:** Programmatically sub-samples and filters the public `ai4bharat/samanantar` parallel corpus (`hi` configuration) to retain roughly 7,000 highly domain-specific parallel sentence pairs (~14,000 documents total). The extraction pipeline screens data through tiered validation layers (strict, medium, and loose) matching core medical keywords, anchor terms, contextual anatomy words, and phrase-level clinical patterns while discarding non-medical noise.


* **Inverted Index Construction:** Constructs a complete local inverted index mapping each lemmatized and preprocessed English term to its respective document IDs alongside within-document term frequencies ($TF$).


* **Vector Space Model Vectorization:** Transforms the cleaned textual document collections into numerical matrix elements using scikit-learn's `TfidfVectorizer`. The vectorizer is configured to support sublinear $TF$ scaling, $L_2$ normalization, and multi-word token tracking via unigram and bigram ranges to effectively capture critical multi-word clinical phrases like "heart disease" or "blood pressure".


* **Text Mining Enhancement (Query Expansion):** Implements pseudo-relevance feedback for query expansion. The pipeline takes the top-ranked document pool from an initial baseline search, analyzes the most informative terms based on their document frequency and Inverse Document Frequency ($IDF$) weights, and automatically appends the strongest unseen terms to the search query to mitigate vocabulary mismatches.


* **Dictionary-Based Cross-Lingual Mapping:** Incorporates cross-lingual query translation to break script barriers. By computing a word co-occurrence probability dictionary from the parallel corpus training lines, it maps Hindi query terms to their top three most likely English counterparts, allowing cross-lingual text matching inside a unified $TF-IDF$ space.


* **Simulated Web Search Interface:** Employs a text-processing module that calculates relevance ranking scores via cosine similarity. It formats the top 10 final outputs into a user-friendly layout complete with metadata identifiers, automatic windowed snippet generation, and matching query term highlighting (`**term**`).


* **Latent Dimensional Projection:** Includes a Truncated Singular Value Decomposition (`TruncatedSVD`) component to reduce sparse vector dimensions into 2D cluster coordinates, visually mapping out latent topical structures across the underlying document collections.



---

### System Evaluation Metrics

* **Evaluation Protocol:** Evaluated using a manually curated benchmark set of 30 specialized medical and symptom-focused queries. Because the dataset lacks human-annotated ground truth, a document's true relevance is programmatically approximated using a hybrid heuristic that combines a cosine similarity threshold with a check for key medical terms.


* **Performance Scores:**
* **Mean Precision@10:** 0.2067


* **Mean Recall@10:** 0.1722


* **Mean Average Precision (MAP):** 0.1189




* **Performance Analysis:** The evaluation framework compares the baseline VSM system against the query-expanded configuration. The results show that while conservative query expansion successfully improves recall across queries with high synonym variance, it occasionally introduces lexical noise that can degrade precision, emphasizing the balancing act required when handling highly specialized medical vocabularies.
