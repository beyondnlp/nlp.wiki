# openFST
* http://www.openfst.org/twiki/bin/view/FST/FstExamples

* WFST를 구현하기 위해서는 openfst를 사용할수 있어야 한다.
* 오픈소스이기도 하고 사용법 역시 간단하다.

# openFST format( AT&T 포맷을 기본으로 한다 )
  * # arc format
    * src dest ilabel olabel [weight]
  * final state : state [weight]
  * test.fst
```
#src  des   i    o    weight
  0    1    a    x    .5
  0    1    b    y    1.5
  1    2    c    z    2.5
  2    3.5
```
  
  * isyms.txt
```
<eps> 0
  a   1
  b   2
  c   3
```   

  * osyms.txt
```
<eps> 0
  x   1
  y   2
  z   3
```


# fstcompile
  * compile

  ```
     $ fstcompile --isymbols=isyms.txt --osymbols=osyms.txt text.fst binary.fst
  ```

 * compile & save fst format
  
  ```
     $ fstcompile --isymbols=isyms.txt --osymbols=osyms.txt --keep_isymbols --keep_osymbols text.fst binary.fst
  ```