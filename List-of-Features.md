## Surface features

### Average word length
Arguments: None  
ID : 1  
Description: Calculates the length average word length (total words length/ number of words) per sentence.

### Syllable ratio
Arguments: None  
ID : 2  
Description: counting the number of vowel-sequences that are delimited by consonants or space in a word, normalized by the number of tokens in the sentence.  

### Parse tree depth (In progress)
Arguments: None  
ID : 8  
Description: Calculates the depth of the sentence's parse tree

### Sentence length
Arguments: None  
ID : 10  
Description: Calculates the length of each sentence in words.

## Lexical features

### Lexical density
Arguments: 1- Flag (0/1) indicating given POS tagged input. 2- list of POS tags (comma separated) 3- POS tagged file path (if flag is 1) e.g. 0,NN or 1,NN,c:\\tagged.txt  
ID : 3  
Description: The frequency of tokens that are not nouns, adjectives, adverbs or verbs. Computed by dividing the number of tokens not tagged with the given POS tags by the number of tokens in the sentence.

### Lexical richness (type-token ratio)
Arguments: None  
ID : 11  
Description: The ratio of unique tokens in the sentence over the sentence length.

### Lexical to tokens
Arguments: 1- Flag (0/1) indicating given POS tagged input. 2- list of POS tags (comma separated) 3- POS tagged file path (if flag is 1) e.g. 0,NN or 1,NN,c:\\tagged.txt  
ID : 12  
Description: The ratio of lexical words (given POS tags) to tokens in the sentence.

## Bag of ngrams features

### Ngram bag of words
Arguments: 1- N in ngram. 2- Cutoff frequency. e.g. 1,2 (Uni-grams that at least occur twice)  
ID : 4  
Description: Ngram bag of words

### Ngram bag of POS
Arguments: 1- N in ngram. 2- Cutoff frequency. 3- (Optional) Tagged POS input  e.g. 1,2 (Uni-grams that at least occur twice) or 1,2,c:\\taggedInput.txt  
ID : 5  
Description: Ngram bag of POS

### Ngram bag of mixed words
Arguments: 1- N in ngram. 2- Cutoff frequency. e.g. 1,2 (Uni-grams that at least occur twice)  
ID : 6  
Description: Ngram bag of mixed words, sentences are tagged and only tags that start with J,N,V, or R are left, the others are actual words.

### Ngram bag of lemmas
Arguments: 1- N in ngram. 2- Cutoff frequency. e.g. 1,2 (Uni-grams that at least occur twice)  
ID : 7  
Description: Ngram bag of lemmas (lemmatized using nltk WordNetLemmatizer)


## Language model features

### Perplexity language model
Arguments: 1- Flag (0/1) Given SRILM language model . 2- Ngram of LM and feature. 3- (if flag is 1) Language model file path. e.g. 0,3 (Trigrams language model) or 1,3,models\myLM.lm  
ID : 17  
Description: Using SRILM ngram compute sentence scores (log probabilities) and perplexities from the sentences.

### Perplexity language model POS
Arguments: 1- Tagged input flag (1/0) 2- Given LM flag (0/1) 3- Given tagged Corpus flag (0/1). 4- Ngram order of model and feature --Flag params-- 5- Tagged POS file path (if Tagged inp. flag) 6-LM file Path (if LM flag). 7- Tagged Corpus path (if no LM flag but Tagged Corpus flag)  
ID : 18  
Description: Using SRILM ngram compute sentence scores (log probabilities) and perplexities from the POS tagged sentences.

## Word embeddings features

### Word vector average
Arguments: 1- Vector length (default 100)  
ID : 33  
Description: Trains a word2vec model (gensim) and gets the average of all word vectors per sentence.


