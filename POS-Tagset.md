## Motivation
We can use any of the standard tagsets followed by the NLP community. However, most tagsets do not have any underlying logic behind their tag - be it [Penn Treebank](http://www.cis.uni-muenchen.de/~schmid/tools/TreeTagger/data/Penn-Treebank-Tagset.pdf), [Brown](https://www.comp.leeds.ac.uk/ccalas/tagsets/brown.html) or [C5](http://www.natcorp.ox.ac.uk/docs/c5spec.html). In almost all these cases, a fixed length, pre-defined string is used to shorthand a tag.

It makes some sort of logical sense to construct a tag that is based on certain properties of the word (and the part of speech we have assigned to it).

## 