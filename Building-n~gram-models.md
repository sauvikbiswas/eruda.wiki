The corpus module can be used to create an n-gram from a text. The class can be initialised by issuing the following -
```
from corpus import ngram
ngobj = ngram()
```

It is possible to add text to this `ngram` object. However, it inherently doesn't know how to tokenize the input text. For that the `set_tokenizer()` method is called with a sequence of Pre- and Post- substitution vectors and an array of filenames which would contain function based tokenizing rules.
```
presubvector = [('r', 'test/pre_tokenizer.regexp'),
		('a', 'test/abbreviation.list')]
postsubvector = [('f', 'test/post_functions.list')]
funcrepolist = ['test/fnscanner.py']
ngobj.set_tokenizer(presubvector, postsubvector, funcrepolist)
```

Please note that `presubvector` and `postsubvector` requires a list of 2-tuples each. Each tuple must be of the form `(<type>, <filename>)`, where `<type>`

_See:_ [[Tokenizing in Eruda]]

# Histogram and Probability
n-Gram 
![P(x_i|x_{i-1})](http://mathurl.com/htvnjp5.png)