## Concepts

### What are stop words?

Stopwords are the words in any language which does not add much meaning to a sentence. They can safely be ignored without sacrificing the meaning of the sentence. For some search engines, these are some of the most common, short function words, such as ```the```, ```is```, ```at```, ```which```, and ```on```. In this case, stop words can cause problems when searching for phrases that include them, particularly in names such as “The Who” or “Take That”.

### When to remove stop words?

If we have a task of text classification or sentiment analysis then we should remove stop words as they do not provide any information to our model, i.e **keeping out unwanted words out of our corpus**, but if we have the task of language translation then stopwords are useful, as they have to be translated along with other words.

It is recommended to remove **Stop Words** if our task to be performed is one of *Language Classification*, *Spam Filtering*, *Caption Generation*, *Auto-Tag Generation*, *Sentiment analysis*, or something that is related to text classification.

On the other hand, if our task is one of *Machine Translation*, *Question-Answering problems*, *Text Summarization*, *Language Modeling*, it’s better not to remove the stop words as they are a crucial part of these applications.

### Pros and Cons

**Pros**<br>

* Stop words are often removed from the text before training deep learning and machine learning models since stop words occur in abundance, hence providing little unique information which can be used for classification or clustering

* On removing Stop Words, dataset size decreases, and the time to train the model also decreases without a huge impact on the accuracy of the model.

* Stop Word removal can potentially help in improving performance, as there are fewer and only significant tokens left. Thus, the classification accuracy could be improved

**Cons**<br>

* Improper selection and removal of stop words can change the meaning of our text. So we have to be careful in choosing our stop words. For example, 

```
"This movie is not good"
```

If we remove ```not``` in pre-processing step the sentence (this movie is good) indicates that it is positive which is wrongly interpreted.

## Implementing Stop Word Removal

### Using NLTK library

It is a suite of libraries and programs for symbolic and statistical Natural Language Processing for English written in Python.

```python
# importing NLTK libarary stopwords 
import nltk
from nltk.corpus import stopwords
# Downloader below may not work behind a proxy. 
nltk.download('stopwords')
nltk.download('punkt')
from nltk.tokenize import word_tokenize

print(stopwords.words('english'))

# random sentecnce with lot of stop words
sample_text = "Oh man, this is pretty cool. We will do more such things."
text_tokens = word_tokenize(sample_text)

tokens_without_sw = [word for word in text_tokens if not word in stopwords.words('english')]

print(text_tokens)
print(tokens_without_sw)
```

The Output would be

**List of stop words**<br>
```
['i', 'me', 'my', 'myself', 'we', 'our', 'ours', 'ourselves', 'you', "you're", "you've", "you'll", "you'd", 'your', 'yours', 'yourself', 'yourselves', 'he', 'him', 'his', 'himself', 'she', "she's", 'her', 'hers', 'herself', 'it', "it's", 'its', 'itself', 'they', 'them', 'their', 'theirs', 'themselves', 'what', 'which', 'who', 'whom', 'this', 'that', "that'll", 'these', 'those', 'am', 'is', 'are', 'was', 'were', 'be', 'been', 'being', 'have', 'has', 'had', 'having', 'do', 'does', 'did', 'doing', 'a', 'an', 'the', 'and', 'but', 'if', 'or', 'because', 'as', 'until', 'while', 'of', 'at', 'by', 'for', 'with', 'about', 'against', 'between', 'into', 'through', 'during', 'before', 'after', 'above', 'below', 'to', 'from', 'up', 'down', 'in', 'out', 'on', 'off', 'over', 'under', 'again', 'further', 'then', 'once', 'here', 'there', 'when', 'where', 'why', 'how', 'all', 'any', 'both', 'each', 'few', 'more', 'most', 'other', 'some', 'such', 'no', 'nor', 'not', 'only', 'own', 'same', 'so', 'than', 'too', 'very', 's', 't', 'can', 'will', 'just', 'don', "don't", 'should', "should've", 'now', 'd', 'll', 'm', 'o', 're', 've', 'y', 'ain', 'aren', "aren't", 'couldn', "couldn't", 'didn', "didn't", 'doesn', "doesn't", 'hadn', "hadn't", 'hasn', "hasn't", 'haven', "haven't", 'isn', "isn't", 'ma', 'mightn', "mightn't", 'mustn', "mustn't", 'needn', "needn't", 'shan', "shan't", 'shouldn', "shouldn't", 'wasn', "wasn't", 'weren', "weren't", 'won', "won't", 'wouldn', "wouldn't"]
```
**Note**: In case you are behind a proxy you will get an [error of in this post](https://stackoverflow.com/q/52076153/1773841)

**Tokenized text with stop words:**<br>
```
['Oh', 'man', ',', 'this', 'is', 'pretty', 'cool', '.', 'We', 'will', 'do', 'more', 'such', 'things', '.']
```

**Tokenized text without stop words:**<br>
```
['Oh', 'man', ',', 'pretty', 'cool', '.', 'We', 'things', '.']
```

### Using SpaCy Library

```python
import spacy
from nltk.tokenize import word_tokenize
# loading english language model of spaCy
en_model = spacy.load('en_core_web_sm')
# gettign the list of default stop words in spaCy english model
stopwords = en_model.Defaults.stop_words

sample_text = "Oh man, this is pretty cool. We will do more such things."
text_tokens = word_tokenize(sample_text)
tokens_without_sw= [word for word in text_tokens if not word in stopwords]

print(text_tokens)
print(tokens_without_sw)
```

### Using Gensim Library

```python
from gensim.parsing.preprocessing import remove_stopwords

sample_text = "Oh man, this is pretty cool. We will do more such things."
sample_text_NSW = remove_stopwords(text)

print(word_tokenize(sample_text))
print(word_tokenize(sample_text_NSW))
```

### Custom stop words

If you feel that the default stop words in any python NLP language tool are too many and are causing loss of information, or are too less to remove all unnecessary words in your corpus, then we can opt for custom stop words list.

```python
# importing NLTK libarary stopwords 
import nltk
from nltk.corpus import stopwords
nltk.download('stopwords')

stopwords_default = stopwords.words('english')
print(len(stopwords_defaut))

stopwords_default.append('like')
print(len(stopwords_default))

# for adding multiple words
stopwords_default.extend(['marvel', 'ghost'])
print(len(stopwords_default))
```

**Source**
* https://medium.com/@saitejaponugoti/stop-words-in-nlp-5b248dadad47
