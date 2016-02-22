# Substitution vector
Tokenization in Eruda is the conversion of a string into a list of strings. Each fragment is the smallest useful entity and has a specific meaning, be it lexical or symbolic. What the fragments would be or how thry would be useful to the end user is left to the user's discretion.

Eruda uses a one-way sequence of alterations to tokenize a string. This sequence is collectively known as a substitution vector. An object passes through every element of the vector and breaks itself up into many fragments. An element of substitution vector may even join broken fragments together.

## Pre- and Post- Substitution vectors
There are two levels of substitution vectors available to the end user. The Pre- operates on strings and returns strings. The Post- operates on a list of strings and returns a list of strings. 

These fragments are separated by one or more blank spaces. This is by design. The idea is to pass the final string into a `string.split(' ')` and obtain a sequence of meaningful words. At this point, i.e. post splitting, no semantic, lexical or sentimental meaning is associated with any word. However, the formatted string would be good enough to be passed to some parser.

### Limitations of using space as a delimiter
Sometimes space doesn't represent a delimiter. One example could be the names of places that begin with the word 'San' -- like San Francisco or San Jose. One way to address such a case is to do the following substitution, `San Francisco -> San_Francisco`. This method holds good in most cases as underscore is not a usual character in the English language and entities with prior underscore remains as is.

A simple period, '.', is usually the end of a sentence and hence must be a separate spaced entity. One way to achieve this is to use the following substitution as the first (or one of the very first operation).
```
# '.' conditioning. Skips numbers (float representations)
\.([^0-9])
 . \1
```
Although it takes care of any float representation of numbers (or place separator if the number is represented in European style), it fails to address the case of abbreviations. Since abbreviations are specific in nature, they are treated as a special class of substitution.

The `add_abbrev()` function reads a file and generates a sequence of substitution vectors. This assumes that a word like `Mr. Jones` has become `Mr . Jones` due to the aforementioned substitution. The substitution vectors generated would reverse that process. It also takes care of file extension. Thus, `filename.py`, which had become `filename . py` would see a reversal if the phrase `.py` is included in the abbreviation file.  