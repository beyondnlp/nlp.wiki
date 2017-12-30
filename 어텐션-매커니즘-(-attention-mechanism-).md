* stanford nlp attention
http://nlp.stanford.edu/pubs/emnlp15_attn.pdf

* A Brief Overview of Attention Mechanism 
https://medium.com/@Synced/a-brief-overview-of-attention-mechanism-13c578ba9129

* 어텐션 매커니즘
https://ratsgo.github.io/from%20frequency%20to%20semantics/2017/10/06/attention/

바닐라 rnn에서 vanishing gradient를 해결하기 위해 나온 lstm에서도
문자열이 길어지면 앞쪽에 입력한 정보가 유명무실해지는 문제가 발생한다.
이런 문제를 효과적으로 해결하기 위해 나온 알고리즘이 attention이다.
이를 좀더 이해가 쉽게 설명하면

나는 맥주가 좋다는 의미의 독일어 문장(Ich mochte ein bier)과 영어 문장(I’d like a beer)이 있다고 할 때
![encoder2decoder](https://imgur.com/6mbfPZR)
beer은 bier에 영향을 받는 다는 것을 알 수 있고 이를 알고리즘화 한 것이다.
beer를 예측할 때 bier이외에 것은 별다른 신경을 쓸 필요가 없고 오히려 성능을 저하시키는 요인이 되기 때문에
bier에 집중하겠다는 의미이다.
( 이 부분을 보다 보니 SMT에서 word alignment와 유사한 개념이 아닌가 하는 생각이 들었다 )

그러면 어떻게 이를 구현할 것인가

![attention](https://medium.com/@Synced/a-brief-overview-of-attention-mechanism-13c578ba9129)



