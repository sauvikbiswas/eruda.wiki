The corpus module can be used to create an n-gram from a text. The class can be initialised by issuing the following -
```
from corpus import ngram
ngobj = ngram()
```

It is possible to add text to this `ngram` object. However, it inherently doesn't know how to tokenize the input text. For that the `set_tokenizer()` method is called 
```
presubvector = [('r', 'test/pre_tokenizer.regexp'),
		('a', 'test/abbreviation.list')]
postsubvector = [('f', 'test/post_functions.list')]
funcrepolist = ['test/fnscanner.py']
ngobj.set_tokenizer(presubvector, postsubvector, funcrepolist)
```
See: [[Tokenizing in Eruda]]
# Histogram and Probability
n-Gram 
![P(x_i|x_{i-1})](http://mathurl.com/htvnjp5.png)