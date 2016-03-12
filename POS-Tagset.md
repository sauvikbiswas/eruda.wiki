## Motivation
We can use any of the standard tagsets followed by the NLP community. However, most tagsets do not have any underlying logic behind their tag - be it [Penn Treebank](http://www.cis.uni-muenchen.de/~schmid/tools/TreeTagger/data/Penn-Treebank-Tagset.pdf), [Brown](https://www.comp.leeds.ac.uk/ccalas/tagsets/brown.html) or [C5](http://www.natcorp.ox.ac.uk/docs/c5spec.html). In almost all these cases, a fixed length, pre-defined string is used to shorthand a tag.

It makes some sort of logical sense to construct a tag that is based on certain properties of the word (and the part of speech we have assigned to it).

## Classification and Base Nomenclature
At this point, we will not restrict the length of the tag itself to 3 or 4 bytes as done by the other tagsets. Instead, we will go ahead and set some rules. 

1. The first letter, ![T_1](http://mathurl.com/4dgoee7.png), of the tag will always point to the type (base attribute).
2. The rest of the letters, called attributes, can be in any order. For a given tag subset of a particular part of speech, a single attribute can be chosen from a set of predefined attributes.
![T_k = X_i; X_i \in \{x_{1i},x_{2i},...,x_{mi}\}](http://mathurl.com/zo3tj6a.png)
3. The attributes should all be mutually exclusive, across all attribute sets.
![X_i \cap X_j = \{\}; i \neq j](http://mathurl.com/gsvh3ht.png)

# Part of Speech base attribute
Let us go ahead a define the base attributes we will use.
* N: Noun; sheep, John, love
* V: Verb; run, can
* J: Adjective; white, good, fifth
* R: Adverb; here, very, slowly
* D: Determiner; a, an, the, this, that
* P: Preposition;
* G: Particle
* I: Pronoun
* C: Conjunctions
* E: Interjections
* 1: Cardinals
* X: Symbols
