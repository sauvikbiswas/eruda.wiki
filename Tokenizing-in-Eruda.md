# Substitution vector
Tokenization in Eruda is the conversion of a string into a list of strings. Each fragment is the smallest useful entity and has a specific meaning, be it lexical or symbolic. What the fragments would be or how they would be useful to the end user is left to the user's discretion.

Eruda uses a one-way sequence of alterations to tokenize a string. This sequence is collectively known as a **substitution vector**. A string passes through every element of the vector and alters itself. 

Formally, if the substitution vector is defined as
`V = (f1, f2,... fn)`
and the initial state of string as S0, then the kth function, fk, would alter the string as
`Sk = fk(Sk-1)`
or, 
`Sn = fn(fn-1(fn-2...(f1(S0))...)) = V(S0)`

## Ways to write a substitution vector
Eruda's tokenizer allows the user to write three types of substitution vectors. The first is a standard RegEx substitution, the second is an abbreviation specific contraction and the third is a vector composed of custom functions.

First, one must initialise the tokenizer -
```
from parser import tokenizer
tokobj = tokenizer()
```

### RegEx substitutions `add_regex()`
This function reads a file which has a sequence of finds and replaces written in it. The file may have comment lines marked with a `#`. These lines are ignored. Here is a sample file.
```
# '.' conditioning. Skips numbers (float representations)
\.([^0-9])
 . \1
# End of sentence conditioning for non '.'.
([^ ])(\?|!|,) *([A-Za-z0-9]|$)
\1 \2 \3
# - conditioning
([A-za-z.])- *
\1 - 
# End of string conditioning
([.!?])$
 \1
# End of string conditioning if no punctuation is present
([^.!?])$
\1 .
# San Francisco is one word. So are most 'San's
San 
San_
# n't transform
([a-z])(n't)
\1 \2
```

This file can be read into the parser by using the `add_regex()` method
```
tokobj.add_regex(regexfile)
```

The sequence or RegEx substitutions is preserved as the composition of functions is not commutative.

### Abbreviation substitutions `add_abbrev()`
The user can supply a list of abbreviations mentioned in a file. The tokenizer reconstructs a series of RegEx based operations that can reverse the damage done by a false spread like this
```
# '.' conditioning. Skips numbers (float representations)
\.([^0-9])
 . \1
```

So, a string like, `filename.java`, would have become `filename . java` or a string like `Mr. Jones` would have become `Mr . Jones`. By defining abbreviations, it is possible to fix such a false spread.

Here is an example of what the abbreviation file can contain
```
Mr.
Mrs.
.java
.ch
I.O.U.
St.
```

This file can be read into the parser by using the `add_abbrev()` method
```
tokobj.add_abbrev(abbrevfile)
```

Since abbreviations are specific in nature, they are treated as a special class of substitution.

### Function based substitutions `add_function_repo()`, `add_function()`
There maybe instances that alterations to the string has to be made using some logic that is difficult to express through a series of standard RegEx substitutions. It may be far easier to write a simple function that does this job.

The user can write any number of custom functions in a file, say `functions.py`, of this format `string <- function(string)`. Let us assume that there is a function that reads all names of books and converts all spaces between the words to underscores. The details of this implementation maybe left to the user but let us assume that the function is called `format_book_names`.

The creation of a function based substitution vector involves two steps. The first is to read all the available functions into the program. In our case, it would be reading all functions in `functions.py`. This is done by invoking the method `add_function_repo()`.
```
tokobj.add_function_repo('function.py')
```

There are two requirements to any function in function file. Firstly, the function should be a level 1 function in the Python file (i.e., the def statement must have an indentation of 0). Secondly, the function must accept one and only one argument. Any function that doesn't meet these criteria are automatically not added to the repository.

There is another inherent check that can be performed - if the function is of the form `string <- function(string)`. This can be called by setting the optional argument `test` to `True`.
```
tokobj.add_function_repo('function.py', test=True)
```

Testing could be a costly affair. Also, a function may be broken. In such a case, the tokenizer will stop and propagate the exception thrown by the function.

Adding of the function(s) to the tokenizer object is not enough. We really do not know where to use them or in what sequence to use them. To do so, a sequence of functions must be created and stored in a file. The same function can be called multiple times in the sequence if that is the intended operation the user is looking for. The file might look like this.
```
functions.format_book_names
functions.format_author_names
numerics.format_phone_numbers
numerics.format_zip_codes
```

Here we assume that there are two files called `functions.py` and `numerics.py` containing the corresponding functions and that these have already been scanned and added to the tokenizer object's function repository using `add_function_repo()`.

The second step is to add the sequence of operating functions using the `add_function()` method. This is fairly simple.
```
tokobj.add_function(fnvectfile)
```

This operation appends the function operations to the already existing substitution vector.

## Creating a mixed sequence of RegEx, abbreviation and function vector

It is possible to order the elements in substitution vectors by calling the corresponding functions in desired sequence. The following sequence of operations will add functions from `fnvectfile1` followed by abbreviation corrections from `abbrevfile1` and then finally more functions from `fnvectfile2`.
```
tokobj.add_function(fnvectfile1)
tokobj.add_abbrev(abbrevfile1)
tokobj.add_function(fnvectfile2)
```

It must be noted that in its current state, it is impossible for the parser to read a mixed chunk of operations (a mix of RegEx, abbreviations and functions) from a single file. This maybe a possible area of improvement.

# Using substitution vectors post-split
There are two levels of substitution vectors available to the end user. The default substitution vector (the Pre- vector) operates on strings and returns strings. It is possible to alter strings after the split has already taken place. The Post- level substitution vector operates on each element of a list of strings and returns a list of strings. 

It is possible to add a RegEx substitution, abbreviation definition or function to the Post- level substitution vector by adding the optional parameter `op_seq='post'`
```
tokobj.add_subvect(regexfile, op_seq='post')
tokobj.add_abbrev(abbrevfile, op_seq='post')
tokobj.add_function(fnvectfile, op_seq='post')
```

Just like the default Pre- level substitution vectors, the sequence of Post- level substitution vectors can be constructed by calling any of these definitions in order of preference.

# Usage of space as an implicit delimiter
Eruda treats space as an implicit delimiter. The fragments are separated by one or more blank spaces. This is by design. The idea is to pass the final string into a `string.split(' ')` and obtain a sequence of meaningful words. At this point, i.e. post splitting, no semantic, lexical or sentimental meaning is associated with any word. However, the formatted string would be good enough to be passed to some parser.

### Example: San Francisco is one single entity
Sometimes space doesn't represent a delimiter. One example could be the names of places that begin with the word 'San' - like San Francisco or San Jose. One way to address such a case is to do the following substitution, `San Francisco -> San_Francisco`.
```
# San Francisco is one word. So are most 'San's
San 
San_
```
This method holds good in most cases as underscore is not a usual character in the English language and entities with prior underscore remains as is. It is also possible to define a reverse behaviour and operate on post split.
```
# Reversing the San Francisco damage
San_
San 
```

This works perfectly as Post- level substitution vectors do not create or delete fragments.
