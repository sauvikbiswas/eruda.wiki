The corpus module can be used to create an n-gram from a text. The class can be initialised by issuing the following -
```
from corpus import ngram
ngobj = ngram()
```

# Tokenizing for unigram
It is possible to add text to this `ngram` object. However, it inherently doesn't know how to tokenize the input text. For that the `set_tokenizer()` method is called with a sequence of Pre- and Post- substitution vectors and an array of filenames which would contain function based tokenizing rules.
```
presubvector = [('r', 'test/pre_tokenizer.regexp'),
		('a', 'test/abbreviation.list')]
postsubvector = [('f', 'test/post_functions.list')]
funcrepolist = ['test/fnscanner.py']
ngobj.set_tokenizer(presubvector, postsubvector, funcrepolist)
```

Please note that `presubvector` and `postsubvector` requires a list of 2-tuples each. Each tuple must be of the form `(<type>, <filename>)`, where `<type>` is either `'r'`, `'a'` or `'f'` representing RegEx based, abbreviation based or function based substitution vector.

The tokenizer object configured using the aforementioned method is stored in `ngobj.tokenizer`. This tokenizer is then used to split the stream of text to unigrams.

_See:_ [[Tokenizing in Eruda]]

# Histogram and Probability
The n-gram object is now ready to accept texts. Typically, the `update()` method is called to digest the corpus. It is also possible to mention the 'n' of the n-grams to be generated.
```
ngobj.update('test/pg108.txt', order=3)
```
Here, the order is set to three. This means that the program will generate unigrams, bigrams and trigrams from the supplied text.

 n-Gram 
![P(x_i|x_{i-1})](http://mathurl.com/htvnjp5.png)