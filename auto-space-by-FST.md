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
```
0   1   의  의
0   2   도  도
0   3   죽  죽
3   4   음  음
4   5   @0@ /nc
5   6   로  로
5   7   의  의
5   2   도  도
5   3   죽  죽
7   4   도  도
7   8   @0@ /js
8   1   의  의
8   2   도  도
8   3   죽  죽
6   8   @0@ /js
2   4   로  로
1   4   도  도
5
8

```
* 위와 같은 at&t포맷을 보면 weight를 어떻게 부여할지 잘 모르겠다.
```
7   4   도  도
7   8   @0@ /js
```
* 7번 노드는 4번 노드, 8번 노드 두 가지 경로로 이동 가능하다.
* 두가지 노드 중 하나에 weight를 높이면 해당 경로로 이동할 가능성이 높다.


----
```
define k1 e k -> 다 ;
define k2 e k d -> 당 ;
define k3 d m a -> 음 ;
define test k1 .o. k2   .o. k3 ;
regex test;

apply down> ekdma
다음
apply down> ekd
다d
```
* 위 처럼 오토마타를 구성하면 e에 '다'와 '당' 두가지가 만들어지는 문제가 발생한다.( '다' 만 되거나 '당'만 된다 )
