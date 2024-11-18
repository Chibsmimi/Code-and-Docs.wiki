# Lecture 5

## NPL 
Natural Language Processing (NLP) is a branch of artificial intelligence that enables machines to understand, interpret, and respond to human
language in a valuable way. It involves the interaction between computers
and humans using natural language, making it crucial for applications like
voice assistants, chatbots, translation tools, and sentiment analysis. The
importance of NLP lies in its ability to bridge the gap between human
communication and machine understanding, allowing for more intuitive
interactions with AI systems in various industries such as healthcare, customer service, and education.

## Key NLP Tasks

### Tokenization
* Definition: Tokenization is the process of breaking down text into smaller units such as words, phrases, or sentences. These tokens are the building blocks for further analysis and processing.
* Importance: Tokenization is essential because it helps in structuring unstructured text for various NLP tasks, such as sentiment analysis or machine translation.

### Part-of-Speech Tagging (POS Tagging)
* Definition: This process involves assigning grammatical tags (e.g., nouns, verbs, adjectives) to each word in a sentence.
* Importance: POS tagging helps in understanding the syntactic structure of a sentence, which is critical for tasks like parsing, machine translation, and text generation.

### Named Entity Recognition (NER)
* Definition: NER identifies and classifies entities in text, such as names of people, organizations, locations, and dates.
* Importance: NER is used in tasks like information extraction, question answering, and knowledge graph construction, helping machines identify and understand real-world entities in text.

### Text Classification
* Definition: Text classification involves categorizing text into predefined labels or categories, such as spam detection, topic classification, or sentiment categorization.
* Importance: This task is vital for filtering information and automating processes, such as sorting emails or analyzing customer feedback.

### Sentiment Analysis
* Definition: Sentiment analysis detects emotions or opinions within text, determining whether the sentiment expressed is positive, negative, or neutral.
* Importance: Sentiment analysis is widely used in areas like social media monitoring, customer reviews, and market research, where understanding public opinion is crucial.

These NLP tasks are foundational in modern AI applications, enabling machines to process and respond to human language more naturally and effectively

## Computational Lexicography
Computational Lexicography is the study and development of electronic dictionaries and lexicons using computational methods. It involves leveraging algorithms and digital tools to create, organize, and manage large-scale dictionaries and lexical resources. These lexicons are then used in various natural language processing (NLP) applications to enhance machine understanding of language.

### Importance in NLP
* Dictionaries and lexicons are foundational resources in NLP as they help machines comprehend word meanings, relationships, synonyms, and grammatical structures.
* They are essential for tasks such as machine translation, text mining, and semantic analysis, where accurate word definitions and contexts are critical for language understanding.
* Computational lexicography enables the creation of rich, structured data that can be processed by algorithms, making it easier to develop more efficient and accurate NLP systems.

## What are key aspects of NLP
![image](https://github.com/user-attachments/assets/b896ecc6-a300-438c-8be7-baf1e7ee8204)

## Key Techniques in NLP

### Bag of Words (BoW)
**Definition:** Bag of Words is a simple and widely used technique in NLP that represents a text as an unordered collection of words, disregarding grammar and word order but keeping track of word frequencies. In this model, a document is represented as a vector, where each word corresponds to a dimension, and the value represents the frequency of the word in that document.

**Use Case:** BoW is commonly used in text classification tasks, such as spam detection or sentiment analysis, where understanding the presence or absence of certain words is more important than their order.

## TF-IDF (Term Frequency-Inverse Document Frequency)
**Definition:** TF-IDF is a numerical statistic that reflects how important a word is to a document in a collection or corpus. It combines two factors: term frequency (TF), which measures how often a word appears in a document, and inverse document frequency (IDF), which measures how common or rare the word is across the entire corpus. A higher TF-IDF score means a word is more significant in distinguishing the document from others.

**Use Case:** TF-IDF is useful for information retrieval, ranking the importance of words in documents, and document similarity tasks, such as recommending articles based on content.

![image](https://github.com/user-attachments/assets/6bbb8f0d-fa03-4190-a544-54ecb2701347)

## BM25
**Definition:** BM25 is an advanced ranking function used in information retrieval systems like search engines. It builds on the TF-IDF model but improves the ranking of documents by considering term saturation (diminishing returns as terms are repeated) and document length normalization. BM25 ranks documents based on the relevance of their content to a query.

**Use Case:** BM25 is widely used in search engines to assess the relevance of documents and provide more accurate search

## Word Embeddings (e.g., Word2Vec, GloVe)

### Word Embeddings
**Definition:** Word embeddings are dense vector representations of words in a continuous vector space, capturing semantic relationships between words. Word2Vec and GloVe are popular algorithms for generating word embeddings. 

Unlike Bag of Words or TF-IDF, word embeddings take into account the context in which words appear, allowing them to capture more nuanced relationships, such as "king" being closer to "queen" than to "man.

**Use Case:** Word embeddings are used in tasks like machine translation,
question answering, and text similarity, where understanding the semantic meaning of words is essential.

These techniques provide foundational methods for processing and analyzing text in NLP, enabling machines to better understand and generate human language.

## Role of Lexicons in NLP
Lexicons are essential resources in Natural Language Processing (NLP), offering predefined lists of words along with relevant linguistic properties, such as their meanings, sentiment scores, and part-of-speech tags. Lexicons serve as foundational tools for analyzing and understanding text in tasks like machine translation, text classification, and sentiment analysis. They provide structured information that helps algorithms interpret the meaning and emotional tone of words, which is crucial for accurately processing language in tasks like text mining and semantic analysis. Lexicon-based approaches are especially valuable for tasks that require interpretability, as the lexicons provide explicit mappings between words and their meanings.

## Sentiment Analysis Lexicons

### SentiWordNet
**Definition:** SentiWordNet is an extension of WordNet, assigning sentiment scores (positive, negative, and neutral) to each word. It is widely used in sentiment analysis tasks for extracting the emotional tone of words in various contexts.

**Use Case:** This lexicon is commonly used for applications requiring fine grained sentiment detection, such as product reviews or movie rating analysis

### VADER (Valence Aware Dictionary and sEntiment Reasoner)
**Definition:** VADER is a lexicon and rule-based model designed to handle sentiment analysis, particularly suited for social media content due to its ability to handle informal language, emoticons, and abbreviations.

**Use Case:** VADER is often used for real-time sentiment analysis in platforms like Twitter or Facebook, where informal language prevails and quick assessment of public sentiment is necessary.

### AFINN-111
**Definition:** AFINN-111 is a lexicon containing words rated for valence on a scale from negative to positive. It is primarily used for binary or multi class sentiment classification tasks.

**Use Case:** It is commonly applied in sentiment analysis tasks for customer feedback or survey responses where simplicity and quick evaluation of sentiment are essential.

## Lexicon-Based vs. Machine Learning Approaches

### Lexicon-Based Approaches
**Advantages:** These methods rely on predefined word lists, making them easy to implement and interpret. They are particularly effective in smaller datasets or applications requiring transparency and traceability, as they provide clear mappings between words and sentiments.

**Limitations:** Lexicon-based methods may lack flexibility when encountering out-of-vocabulary words or complex contexts. They often struggle with detecting nuanced sentiments or slang not covered by the lexicon.

### Machine Learning Approaches
**Advantages:** ML models are more flexible and can learn patterns from data, making them more adaptable to complex contexts, idiomatic expressions, and evolving language use. They generally perform better in large-scale datasets and can automatically capture more nuanced sentiments.

**Limitations:** Machine learning models can be less interpretable, requiring more resources for training and validation. 

Additionally, they often require extensive labeled data and may suffer from overfitting or bias if not properly managed.

In summary, while lexicon-based methods offer simplicity and interpretability, machine learning models provide greater flexibility and accuracy, making the choice between the two dependent on the specific needs and constraints of the NLP task.

## Text Preprocessing
Text preprocessing is a critical step in Natural Language Processing (NLP), transforming raw text into a format that can be easily analyzed by algorithms. It involves various techniques to clean, structure, and prepare text data before it can be used for tasks such as text classification, sentiment analysis, or machine translation.

### Tokenization
**Definition:** Tokenization refers to the process of splitting text into smaller units, known as tokens. These tokens can be words, subwords, or even characters, depending on the application. For example, a sentence like "Natural Language Processing is fascinating!" could be tokenized into individual words: ["Natural", "Language", "Processing", "is", "fascinating", "!"].

**Importance:** Tokenization helps break down large chunks of text into manageable pieces, making it easier for NLP models to process and analyze language at a finer level, such as word-level or sentence-level analysis.

### Stop Words Removal
**Definition:** Stop words are common words that usually carry little meaning in text analysis (e.g., "and," "the," "is," "in"). Removing these words reduces the noise in the data and helps focus the analysis on the more meaningful words that convey key information.

**Importance:** By removing stop words, algorithms can improve performance in tasks such as text classification or sentiment analysis because they no longer waste resources on processing common but uninformative words. However, stop word removal should be done carefully, as some contexts may require these words

### Handling Polysemy (Polysemy Dilemma)
**Definition:** Polysemy refers to the phenomenon where a single word has multiple meanings. For example, the word "bank" can mean a financial institution or the side of a river. Handling polysemy is essential for accurately interpreting text because the correct meaning depends on the context in which the word appears.

**Solutions:** Techniques like Word Sense Disambiguation (WSD) are employed to resolve polysemy by using the surrounding words (context) to infer the correct meaning. Machine learning models like Word2Vec can also help handle polysemy by learning different word embeddings for the various meanings of a word based on context.

These preprocessing techniques ensure that raw text is transformed into a structured format, allowing machine learning algorithms to work more efficiently and produce more accurate results.

## NLP and Machine Translation
Machine translation (MT) is a key application of Natural Language Processing (NLP), aiming to automatically translate text or speech from one language to another. Over the years, several methodologies have been developed for text translation, each with its own strengths and limitations

### Text Translation Methods
* Translation Methods: Rule-based Systems: Early machine translation systems relied on handcrafted linguistic rules and bilingual dictionaries. These systems translated text by applying syntactic, semantic, and grammatical rules of the source and target languages. While they provided high-quality translations in certain cases, they were limited by their dependency on predefined rules, which made them difficult to scale across diverse languages and contexts.

**Statistical Machine Translation (SMT):** 
SMT emerged as a more data-driven approach, where translation models were built using large bilingual corpora. Instead of relying on rules, SMT used probabilities to predict the most likely translation based on patterns observed in parallel texts. Phrases or words in one language were matched to their translations in another language, and the best translations were selected based on statistical models. However, SMT struggled with complex sentence structures and context beyond short phrases.

**Neural Machine Translation (NMT):**
NMT represents the state of the art in machine translation. It uses deep learning models, particularly Recurrent Neural Networks (RNNs) or Transformer models, to encode entire sentences or paragraphs into high-dimensional vector representations. These vectors capture the meaning of the input text, allowing the model to generate more accurate and contextually appropriate translations. NMT has shown remarkable improvements in fluency and coherence compared to SMT, particularly with the rise of the Transformer-based architecture like Google's BERT and OpenAI’s GPT models.

### Challenges in Machine Translation
* Translating Polysemic Words: One of the major challenges in machine translation is handling polysemic words—words with multiple meanings depending on the context. For instance, the English word "bark" can mean the sound a dog makes or the outer layer of a tree. Choosing the correct meaning in translation is essential to preserving the meaning of the sentence. NMT models mitigate this issue by learning contextual representations of words, but even advanced systems sometimes struggle with ambiguous terms.

* Maintaining Meaning Across Languages: Maintaining meaning during translation can be complex, especially for languages with different grammatical structures, idiomatic expressions, or cultural references. Some languages, for example, use more context-specific information than others. For example, translating gender-neutral sentences from English into gendered languages like French or Spanish requires additional contextual understanding to maintain meaning and avoid errors.

Modern machine translation has evolved from rule-based systems to powerful NMT techniques. Despite the significant advancements, challenges such as polysemy and preserving cultural meaning across languages remain ongoing areas of research in NLP

In linguistics, a corpus is a collection of linguistic data (usually contained in a computer database) used for research, scholarship, and teaching. Also called a text corpus. Plural: corpora.
![image](https://github.com/user-attachments/assets/bf1449c9-c24a-4e59-98d1-2230b82b5b92)

### Tools and Libraries for NLP and Lexicography
* Natural Language Toolkit (NLTK): Popular Python library for building NLP applications.
* SpaCy: Another library used for faster NLP processing.
* Stanford NLP: A suite of NLP tools for text analysis.

![image](https://github.com/user-attachments/assets/d6687201-b755-473e-a8a9-1ca2eca52ff4)

## Computational Lexicography in Practice

### Building and Maintaining Lexicons
Computational lexicography involves the creation of electronic dictionaries or lexicons using corpus data—large collections of text that reflect real-world language usage. The process starts with collecting extensive text corpora, which are then analyzed to identify word frequencies, meanings, usage patterns, and contexts. The goal is to build lexicons that are accurate, comprehensive, and representative of how language is used. Techniques like corpus linguistics are often employed to extract lexical information such as word senses, collocations, and grammatical behavior, making the lexicons useful for tasks like machine
translation, speech recognition, and sentiment analysis.

Once a lexicon is created, it needs to be continually maintained. Words evolve over time, new terms emerge (e.g., from technology or pop culture), and meanings shift, making regular updates necessary. Corpus-based approaches allow lexicographers to detect these changes, helping to keep the lexicon relevant and up-to-date. Additionally, the maintenance process often involves adding multilingual support, integrating synonyms and antonyms, and enriching the entries with semantic annotations, such as word senses, synonyms, and usage notes.

### Annotating and Enriching Dictionaries with Semantic Information
To enhance the utility of lexicons in computational tasks, lexicographers annotate dictionaries with semantic information. This includes assigning word senses, labeling parts of speech, and identifying semantic relations like synonymy, antonymy, and hypernymy. For instance, resources like WordNet are built around semantic networks, where words are connected through relationships that provide context and depth to their meanings. This enrichment allows for better natural language understanding (NLU) by enabling more nuanced interpretations of text, crucial for tasks like semantic search, question answering, and sentiment analysis.

### Use of Crowdsourcing and AI to Build Large-Scale Lexicons
Crowdsourcing and AI are becoming increasingly essential in the development of large-scale lexicons. Platforms like Wiktionary and Wordnik have utilized crowdsourcing to expand their entries by allowing users to contribute definitions, examples, and usage notes. This democratization of
lexicography enables rapid growth in the lexicon, especially for emerging words and regional dialects. AI and machine learning techniques are also being used to automatically extract lexical data from corpora and web sources, significantly accelerating the lexicon-building process. AI-driven models can learn patterns in language, such as common collocations or context-dependent meanings, and help scale up the creation of lexicons for low-resource languages or specialized domains (e.g., medical terminology).

These innovations make it possible to develop more expansive and contextually rich lexicons, supporting a wide range of NLP applications and improving the quality of language-related tasks like machine translation and text classification.

## Applications of NLP and Computational Lexicography
* Search Engines: How computational lexicons improve search accuracy.
* Chatbots and Virtual Assistants: NLP-based interaction using lexicons for understanding.
* Machine Translation: Role of lexicons and syntactic parsing in translation systems.
* Text Summarization: Reducing large texts into concise summaries using NLP techniques.

![image](https://github.com/user-attachments/assets/c215d7d1-5c09-4dd6-aaa8-63fdf35b1e18)

## Challenges and Future Directions
* Ambiguity in Language: Handling polysemy, homonymy, and context sensitivity.
* Multilingual Lexicons: Building resources that support multiple languages effectively.
* Explainable NLP: Making NLP systems more interpretable and transparent, especially when using lexicons.

## Evaluation
![image](https://github.com/user-attachments/assets/56211cb8-8b4b-43f7-9b76-2625276d7f72)
![image](https://github.com/user-attachments/assets/e01d49a6-2d83-4506-98ff-720babbb3466)


Computational lexicography models are evaluated both
quantitatively (using statistical metrics) and qualitatively (through human evaluation and usability testing in NLP applications). This combined approach ensures that lexicons are both linguistically sound and practically useful in a wide range of AI-driven language tasks.

## VADER
![image](https://github.com/user-attachments/assets/904523a0-03b3-4026-9c3a-52f1b550ab58)

## Lexicon
![image](https://github.com/user-attachments/assets/11e54634-d5c6-4c2d-bbaf-5fa58750626c)

## VADER Lexicon Code with Sentiment Analysis
![image](https://github.com/user-attachments/assets/5b856351-55ce-484a-b204-b382b625284b)

## Levels of Sentiment Analysis 
![image](https://github.com/user-attachments/assets/02a50f3a-2b0e-4292-ad2f-9d1bce4f682d)

## Others?
![image](https://github.com/user-attachments/assets/d420445e-a3b0-48ef-bf1a-7be71e6c2431)






































































































































































































































