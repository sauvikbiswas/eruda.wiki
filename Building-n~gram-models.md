# The `ngram` class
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

# n-Gram generation
The n-gram object is now ready to accept texts. Typically, the `update()` method is called to digest the corpus. It is also possible to mention the 'n' of the n-grams to be generated.
```
ngobj.update('test/pg108.txt', order=3)
```
Here, the order is set to three. This means that the program will generate unigrams, bigrams and trigrams from the supplied text. If this argument is not specified, the order is taken to be 2.

## Conditioning of text
The text is tokenized based on `ngobj.tokenizer` and is conditioned. The conditioning involves the following operations

1. Removing empty tokens (`''`) from the list of strings.
2. Splitting of sentences to convert the data into list of list of strings.
3. Bookmarking each sentence with `<s>` and `</s>`.

As an example, we can take the following sentence -
```
Why, he's mending it with his own hands! See how he uses a spanner to tighten that nut!
```
After tokenizing, the sentence might become this list of strings -
```
['Why', ',', 'he', 'is', 'mending', 'it', 'with', 'his', 'own', 'hands', '!',
 'See', 'how', 'he', 'uses', 'a', 'spanner', 'to', 'tighten', 'that', 'nut', '!']
```
And after conditioning the list might become this list of list of strings -
```
[['<s>', 'Why', ',', 'he', 'is', 'mending', 'it', 'with', 'his', 'own', 'hands', '</s>'],
 ['<s>', 'See', 'how', 'he', 'uses', 'a', 'spanner', 'to', 'tighten', 'that', 'nut', '</s>']]
```

Note: An improvement to this architecture could be to decouple the conditioning mechanism from the ngram class itself. This will enable the user to write his own conditioning mechanisms.

## Histogram, or keeping count of n-Grams
As soon as the `update()` method is called, a histogram of all possible n-Gram is generated. This can be accessed from `ngobj.histogram`. This is a dictionary in which the `key -> value` pair is of the following form: `(<tuple of ngram>, <count>)`.

It may be noted that if another corpora is appended to the `ngobj` by calling the `update()` method again, the `ngobj.histogram` will be appended.

The vocabulary size is also kept track of and can be accessed from `ngobj.size`.

## Probabilities and MLEs
The maximum likelihood estimate (MLE) of a word ![x_i](http://mathurl.com/2az2c7m.png) given a sequence of word of size n, ![(x_{i-n+1}, ..., x_{i-3}, x_{i-2}, x_{i-1})](http://mathurl.com/zo4lqh7.png) is given by -

![P(x_i|x_{i-n+1}, ..., x_{i-3}, x_{i-2}, x_{i-1}) = \frac{count(x_{i-n+1}, ..., x_{i-3}, x_{i-2}, x_{i-1},x_i)}{count(x_{i-n+1}, ..., x_{i-3}, x_{i-2}, x_{i-1})}](http://mathurl.com/hpcbe8u.png)

This is stored in the variable `ngobj.probability`. For unigram probabilities, the value is computed as -

![P(x_i) = \frac{count(x_i)}{\Sigma count(x_i)}](http://mathurl.com/hfa3o79.png)

One can build various models based on these probabilities. Also, it must be noted that the values stored here aren't actual probabilities but log10 probabilities. Since values are often small and most of the times probabilities are multiplied or divided, storing them in log makes more sense.

The variable `ngobj.frequency` stores the frequency of frequencies of various n-grams and may be of interest if someone wants to use a truncated model.

It must be noted that everytime a new corpora is fed into the `ngram` class using the `update` method, the probabilities and frequency of frequencies are recomputed.