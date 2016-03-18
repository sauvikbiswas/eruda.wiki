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
## The `PSG` class

The `PSG` class is used to represent a data structure that contains grammar and lexicon. The simplest way to initialise the class is by calling it without any arguments.
```
from parser import PSG
psgobj = PSG()
```

This creates a new PSG object with empty grammar rules and empty lexicon set. A new set of grammar and lexicon data can be appended by calling the following functions.
```
psgobj.add_grammar(grammar)
psgobj.add_lexicon(lexicon)
```

It is also possible to initialise the class with these sets upfront.
```
psgobj = PSG(grammar, lexicon)
```

Both the grammar and lexicon data can be accessed by calling the `psgobj.grammar` and `psgobj.lexicon` attributes. While direct modification is easy, it is possible to combine two PSG objects and create a new object by doing this:
```
psgobj_c = psgobj_a + psgobj_b
```

# Modifying the Grammar to obtain Chomsky Normal Form

Chomsky Normal Form (CNF) does a binirization of the grammar. These are the steps taken to do so.

## [DEL](https://en.wikipedia.org/wiki/Chomsky_normal_form#DEL:_Eliminate_.CE.B5-rules): Eliminating ɛ-rules with `CNF_epsilon_removal`
The first objective is to remove the empty rules. One of the rules we encounter is `('NP', ())`. This can be eliminated. Instead, all rules having `NP` in their definition can give rise to additional rules will `NP` dropped.

In the above example, we had a rule `('S', ('NP', 'VP'))`. This will generate a new rule `('S', ('VP',))` and will sit right below the previous rule.

The way to do so is to invoke the method `CNF_epsilon_removal`.
```
psgobj.CNF_epsilon_removal()
```
Using this on the set above will give rise to the following grammar.
```
[('S', ('NP', 'VP')),
 ('S', ('VP',)),
 ('VP', ('V', 'NP')),
 ('VP', ('V',)),
 ('VP', ('V', 'NP', 'PP')),
 ('VP', ('V', 'PP')),
 ('NP', ('NP', 'NP')),
 ('NP', ('NP', 'PP')),
 ('NP', ('PP',)),
 ('NP', ('N',)),
 ('PP', ('P', 'NP')),
 ('PP', ('P',))]
```

## [UNIT](https://en.wikipedia.org/wiki/Chomsky_normal_form#UNIT:_Eliminate_unit_rules): Eliminate unit rules with `CNF_unary_expansion`
At the end of last operation, the grammar rules ended up with a lot of unary rules. For example, `('S', ('VP',))` and `('VP', ('V',))`. Let us take the rule `('S', ('VP',))` and see how it will affect the grammar rules as a whole.

Notice that there are four entries that define the symbol `VP`. Since `('S', ('VP',))`, We can wright duplicate statement for an entry like `('VP', ('V', 'NP'))` which gives rise to an additional rule, `('S', ('V', 'NP'))` that can sit right below `('VP', ('V', 'NP'))`.

Such a substitution may lead to more unary rules and thus the removal must be done recursively.

The way to do so is to invoke the method `CNF_unary_expansion`.
```
psgobj.CNF_unary_expansion()
```
Using this on the set above will give rise to the following grammar.
```
[('S', ('NP', 'VP')),
 ('VP', ('V', 'NP')),
 ('S', ('V', 'NP')),
 ('VP', ('V', 'NP', 'PP')),
 ('S', ('V', 'NP', 'PP')),
 ('VP', ('V', 'PP')),
 ('S', ('V', 'PP')),
 ('NP', ('NP', 'NP')),
 ('NP', ('NP', 'PP')),
 ('PP', ('P', 'NP')),
 ('NP', ('P', 'NP'))]
```

Notice that certain expansions like `('VP', ('V',))` would have given rise to `('S', ('V',))`. Since `V` is not featured in any of the definitions of our grammar set, the program automatically checks if the lexicon has maps for `V`. We can see that entries like `('V', 'fish')` exists. Thus the program adds another entry `('S', 'fish')` to the lexicon. The new lexicon now looks like this
```
[('N', 'people'),
 ('NP', 'people'),
 ('N', 'fish'),
 ('NP', 'fish'),
 ('N', 'tanks'),
 ('NP', 'tanks'),
 ('N', 'rods'),
 ('NP', 'rods'),
 ('V', 'people'),
 ('S', 'people'),
 ('VP', 'people'),
 ('V', 'fish'),
 ('S', 'fish'),
 ('VP', 'fish'),
 ('V', 'tanks'),
 ('S', 'tanks'),
 ('VP', 'tanks'),
 ('P', 'with'),
 ('NP', 'with'),
 ('PP', 'with')]
```

## [BIN](https://en.wikipedia.org/wiki/Chomsky_normal_form#BIN:_Eliminate_right-hand_sides_with_more_than_2_nonterminals): Eliminate rules with more than two non-terminals with `CNF_remove_higher_order`

Rules like `('VP', ('V', 'NP', 'PP'))` can be easily written as two binary definitions. This is equivalent to  `('VP', ('V', '@VP_V'))` and  `('@VP_V', ('NP', 'PP'))`. Thus, any n-ary definition can be rewritten as n-1 binary definitions.

```
pgsobj.CNF_remove_higher_order()
```
converts the grammar rules to the following 
```
[('S', ('NP', 'VP')),
 ('VP', ('V', 'NP')),
 ('S', ('V', 'NP')),
 ('VP', ('V', '@VP_V')),
 ('@VP_V', ('NP', 'PP')),
 ('S', ('V', '@S_V')),
 ('@S_V', ('NP', 'PP')),
 ('VP', ('V', 'PP')),
 ('S', ('V', 'PP')),
 ('NP', ('NP', 'NP')),
 ('NP', ('NP', 'PP')),
 ('PP', ('P', 'NP')),
 ('NP', ('P', 'NP'))]
```

## Trimming the lexicon with `CNF_remove_redundant`
After all these operations, the lexicon might have some maps that don't need to be kept. In the above example, all the lexicon entries that map `N` are useless since the rules do not have an `N` symbol in their definition.
```
psgobj.CNF_remove_redundant()
```
will trim the lexicon to this neat little set.
```
[('NP', 'people'),
 ('NP', 'fish'),
 ('NP', 'tanks'),
 ('NP', 'rods'),
 ('V', 'people'),
 ('VP', 'people'),
 ('V', 'fish'),
 ('VP', 'fish'),
 ('V', 'tanks'),
 ('VP', 'tanks'),
 ('P', 'with'),
 ('NP', 'with'),
 ('PP', 'with')]
```

For more details, read the [wikipedia article](https://en.wikipedia.org/wiki/Chomsky_normal_form).  
**Acknowledgement:** A lot of data (especially all the examples) in this page have been lifted from Chis Manning's [lecture](https://youtu.be/X22NQirAU_Y?list=PL6397E4B26D00A269) on Grammar transformation.