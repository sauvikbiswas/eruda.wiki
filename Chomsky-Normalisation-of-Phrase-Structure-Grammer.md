# Representation of grammar rules and lexicon lists.
Grammar rules are represented as a list of two-tuple. The first one is the symbol and the second one is the definition (or phrase structure). The definition itself is an n-tuple. So, if we want to write `S -> NP VP`, an entry in the list would be `('S', ('NP', 'VP'))`.

Here is a sample grammar list
```
grammar = [('S', ('NP', 'VP')),
           ('VP', ('V', 'NP')),
           ('VP', ('V', 'NP', 'PP')),
           ('NP', ('NP', 'NP')),
           ('NP', ('NP', 'PP')),
           ('NP', ('N',)),
           ('NP', ()),
           ('PP', ('P', 'NP'))]
```


For more details, read the [wikipedia article](https://en.wikipedia.org/wiki/Chomsky_normal_form).
**Acknowledgement:** A lot of data (especially examples) in this page have been lifted from Chis Manning's [lecture](https://youtu.be/X22NQirAU_Y?list=PL6397E4B26D00A269) on Grammar transformation.