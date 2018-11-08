# Regex basics (re Module)

* pattern	matches	example
* \w+	word	'Magic'
* \d	digit	9
* \s	space	' '
* .*	wildcard	'username74'
* '+ or *'	greedy match	'aaaaaa'
* \S	not space	'no_spaces'
* [a-z]	lowercase group	'abcdefg'

***

* split: split a string on regex
* findall: find all patterns in a string
* search: search for a pattern
* match: match an entire string or substring based on a pattern

***
Tokenization

from nltk.tokenize import sent_tokenize
from nltk.tokenize import word_tokenize

re.search()
re.matcg() - from the beginning of the word

***

OR is represented using |
Define a group using ()
Define explicit character ranges using []

pattern	matches	example
[A-Za-z]+	upper and lowercase English alphabet	'ABCDEFghijk'
[0-9]	numbers from 0 to 9	9
[A-Za-z\-\.]+	upper and lowercase English alphabet, - and .	'My-Website.com'
(a-z)	a, - and z	'a-z'
(\s+l,)	spaces or a comma	', '

***

## Bag-of-words

### nlkt word_tokenize
Lemmatization
Stemming
removing Stop words, punctuation

### gensim
Dictionary
Tf-idf with gensim (term frequency - inverse document frequency)

`from gensim.models.tfidfmodel import TfidfModel`
`tfidf = TfidfModel(corpus)`

### NER - Named Entity Recognition (nltk.pos_tag())

nltk.ne_chunk (tree structure)
