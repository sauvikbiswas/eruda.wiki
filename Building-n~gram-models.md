The corpus module can be used to create an n-gram from a text. 
```
from corpus import ngram
ng = ngram()
```
However, it inherently doesn't know how to tokenize the input text.
```
presubvector = [('r', 'test/pre_tokenizer.regexp'),
		('a', 'test/abbreviation.list')]
postsubvector = [('f', 'test/post_functions.list')]
funcrepolist = ['test/fnscanner.py']
ng.set_tokenizer(presubvector, postsubvector, funcrepolist)
```
# Histogram and Probability
n-Gram 
![P(x_i|x_{i-1})](http://mathurl.com/htvnjp5.png)