* **Stop Words**

Words which are filtered out before or after the natural language data (text) are processed. **Stop Words** typically refers to the most common words in a language. All natural language processing tools don't use a single universal list of stop words.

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

**Note**: In case you are behind a proxy you will get an [error of in this post](https://stackoverflow.com/q/52076153/1773841)


**Source**
* https://medium.com/@saitejaponugoti/stop-words-in-nlp-5b248dadad47



TODO: Move below part somewhere else

* **Lemma Tokenization**

* **TF-IDF Vectorizer**