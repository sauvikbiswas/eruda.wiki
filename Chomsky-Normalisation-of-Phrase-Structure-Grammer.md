# Representation of Phrase Structure Grammar
Phrase Structure Grammar is represented using two data structures. The first one is the grammar rules and the second one is the lexicon set.

## Constructing grammar rules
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

One thing to note here would be the rule `NP -> ɛ`, which says that NP may have nothing in it. This is represented as `('NP', ())`. In real life usage, such rules can become handy when we parse the sentence `Go there!`, where the noun phrase, NP, is empty and intrinsically refers to the person to whom the sentence is being spoken to.

## Constructing the lexicon set

A lexicon set is a list of two-tuples. The first one is the symbol and the second one is the lexical entry.
Here is a sample lexicon set
```
lexicon = [('N', 'people'),
           ('N', 'fish'),
           ('N', 'tanks'),
           ('N', 'rods'),
           ('V', 'people'),
           ('V', 'fish'),
           ('V', 'tanks'),
           ('P', 'with')]
```

# Modifying the Grammar to obtain Chomsky Normal Form

Chomsky Normal Form (CNF) does a binirization of the grammar. These are the steps taken to do so.

## [DEL](https://en.wikipedia.org/wiki/Chomsky_normal_form#DEL:_Eliminate_.CE.B5-rules): Eliminating ɛ-rules
The first objective is to remove the empty 

For more details, read the [wikipedia article](https://en.wikipedia.org/wiki/Chomsky_normal_form).  
**Acknowledgement:** A lot of data (especially examples) in this page have been lifted from Chis Manning's [lecture](https://youtu.be/X22NQirAU_Y?list=PL6397E4B26D00A269) on Grammar transformation.