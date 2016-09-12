* Rouzeta Home : https://shleekr.github.io/

# Background knowledge

* foma download url : http://foma.googlecode.com/

* foma notation
** http://foma.sourceforge.net/lrec2010/lrec2010handout.pdf

* explain Rouzeta : https://github.com/dsindex/rouzeta

##  Kyoto Fst Decoder 
kyfd : http://www.phontron.com/kyfd/

## Standard:
```
A B    Concatenation
A | B  Union
A & B  Intersection
A*     Kleene star
A+     Kleene plus
$A     “Contains” a string from A
A-B    Subtraction
~A     Complement of A
A.r    Reverse of A
(A)    Optionally A (same as A | 0)
```

#Transducer-related:
```
A:B      Cross-product of A and B
A .o. B  Composition of A and B
A.i      Invert A
A.u      Extract upper side (domain) of A
A.l      Extract lower side (range) of A
A .P. B  Priority union of A and B
```

## Rewrite operations:
```
A -> B                Rewrite strings in A as B
A (->) B              Optionally rewrite A as B
A -> B || C _ D       Conditional rewrite of A as B (between C and D)
[..] -> B || C _ D    Insert a single B between C and D
A -> B , C -> D ,...  Multiple simultaneous rewrites (w/ or w/o contexts)
A -> B ... C          Markup: insert B before and C after A (w/ or w/o contexts)
```

## Special symbols:
```
0 or []   Epsilon (the empty string)
?         The “any” symbol
.#.       Word boundary in rewrite rules
[ and ]   Grouping symbols for forcing precedence
“ “       Reserved symbols need to be escaped by quotes
```

http://foma.sourceforge.net/dokuwiki/doku.php?id=wiki:morphtutorial
```
+N        for nouns
+V        for verbs
+3P       for third person
+Sg       for singular forms
+Pl       for plural forms
+Past     for past tense
+PastPart for past participle
+PresPart for present participle
```

## example
## english.lexc
```
!!! english.lexc !!!
Multichar_Symbols +N +V +PastPart +Past +PresPart +3P +Sg +Pl
 
LEXICON Root
 
Noun ;
Verb ;
 
LEXICON Noun
 
cat   Ninf;
city  Ninf;
fox   Ninf;
panic Ninf;
try   Ninf;
watch Ninf;
 
LEXICON Verb
 
beg   Vinf;
fox   Vinf;
make  Vinf;
panic Vinf;
try   Vinf;
watch Vinf;
 
LEXICON Ninf
 
+N+Sg:0   #;
+N+Pl:^s  #;
 
LEXICON Vinf
 
+V:0             #;
+V+3P+Sg:^s      #;
+V+Past:^ed      #;
+V+PastPart:^ed  #;
+V+PresPart:^ing #;
```