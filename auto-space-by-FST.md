# autospace by FST
  * Rouzeta 학습용으로 FST기반의 한국어 띄어쓰기 모듈

```
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!                     HPS by FST                    !!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

!noun : /n
!josa : /j


Multichar_Symbols   /j /n


!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

LEXICON Root
        noun ;! 일반명사



LEXICON noun !일반명사
이성친구/n  nNext;
이성동료/n  nNext;

LEXICON josa !조사
을/j    jNext;
이/j    jNext;
는/j    jNext;
로/j    jNext;
만/j    jNext;
은/j    jNext;
가/j    jNext;
과/j    jNext;
와/j    jNext;
도/j    jNext;
들/j    jNext;

LEXICON nNext
        josa;
        finLexicon;

LEXICON jNext
        finLexicon;
LEXICON finLexicon
     # ;

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!! End of Document !!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

```
![hps1](https://github.com/beyondnlp/nlp/blob/master/hps/hps1)


----
```
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!                     HPS by FST                    !!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

!noun : /n
!josa : /j


Multichar_Symbols   /js /nc /b


!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

LEXICON Root
        noun ;! 일반명사

LEXICON noun !일반명사
        죽음/nc nNext;
        의도/nc nNext;
        도로/nc nNext;

LEXICON josa !조사
        의/js   jNext;
        로/js   jNext;


LEXICON nNext
        noun;
        josa;
        finLexicon;

LEXICON jNext
        noun;
        finLexicon;

LEXICON finLexicon
        # ;

!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!! End of Document !!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
~
```
```
!!!!!!!!!!!!!!!!!!!!!!!
! Read hps Lexicon !
!!!!!!!!!!!!!!!!!!!!!!!

read lexc hps.lexc
define Lexicon ;
define josa_lex [ 이 | 가 ];
define josa_tag [ %/nc | %/js ];
define Filter1 %/nc -> %/w  || _ [ 이 | 가 ];
define Filter2 %/nc -> 0;
define Filter3 %/js -> 0;
define Filter4 %/w -> 0;
define test Lexicon
        .o. Filter1
        .o. Filter2
        .o. Filter3
        .o. Filter4
        ;


regex test ;
invert net
att > hps.att;

```
![hps2](https://github.com/beyondnlp/nlp/blob/master/hps/hps2)

* openfst

![hps.png](https://github.com/beyondnlp/nlp/blob/master/hps/hps.png)


* 위 오토마타를 보면  '죽음/의/도로', '죽음/의도/로' 두가지 경로가 모두 존재한다.
* 7번 노드에서 4번 노드(의사) 또는 8번 노드(조사) 두가지 선택이 가능하게 된다.
* 현재는 weight를 동일하게 두었기 때문에 '죽음/의도/로'로 가 결과로 나오는데
* 의/js의 weight를 올리면 '죽음/의/도로'로 선택가능하게 된다.