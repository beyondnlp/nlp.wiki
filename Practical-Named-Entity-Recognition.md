NER의 정의
[NER](https://en.wikipedia.org/wiki/Named-entity_recognition)
```
Named-entity recognition (NER) (also known as entity identification, entity chunking and entity extraction) is a subtask of information extraction that seeks to locate and classify named entities in text into pre-defined categories such as the names of persons, organizations, locations, expressions of times, quantities, monetary values, percentages, etc.
```
요약하면 NER은 텍스트에서 기 정의된 카테고리의 위치와 Named Entities를 분류하는 작업이다.
카테고리에는 인물, 기관, 지역, 시간 표현, 수량, 통화, 퍼센트 등을 의미한다.

이 글에서는 NER을 실무에 사용하기 위해 개발할 때 고려해야 될 것과 중요하게 생각하는 것이 무엇인지 서술한다.

우선 임의의 학습 코퍼스가 존재한다고 가정한다.
학습 코퍼스의 양은 10만 정도이고
총 15개의 대표태그 카테고리로 태깅이 되어 있다.( 세부 태그는 50여개 )
그런데 내가 사용할려고 하는 것은 대표태그가 아니고 세부 태그 중 20여개를 사용하고자 한다.

첫번째 난관
우리가 만나는 첫번째 난관은 alignment이다.
alignmnet은 일반적으로 기계번역에 source language와 target langage간에 매핑할때 자주 사용하는 개념인데
NER을 하게 되도 비슷한 문제를 만나게 된다.
NER 코퍼스는 Plain txt형식으로 돼 있고 Entity는 <>로 둘어쌓인 형태이다.

예시:

```
오늘 <김어준의 뉴스공장:ETC_PROGRAM>을 들었다.
```

그런데 이후에 다시 설명하겠지만 NER을 하기 위해서는 형태소 분석이 선행된다.
어절의 경계를 만들기 위해서도 그렇고 CRF로 학습하기 위한 CONLL[CONLL](https://github.com/Franck-Dernoncourt/NeuroNER/blob/master/data/conll2003/en/test.txt) 형식의 데이터를 만들기 위해서도 필요한 작업이다.

NER 코퍼스를 plain text로 만들고 이 문서를 형태소 분석을 한다
그러면 형태소 분석 문자열이 만들어지고
NER Original corpus에 alignment하는 작업을 해야 한다.
이 작업은 어려운 작업은 아니지만 상당히 번거로운 작업이다.
이 작업이후에 학습 데이터에서 gazette를 추출한다.
gazette는 NER의 기분석 사전이라고 생각하면 된다.

이제 다른 문제를 살펴보겠다. 
아래의 문장이 학습 데이터에 있다고 치자


'''
<김어준의 뉴스공장:ETC_PROGRAM>
```

요구사항에는 ETC_PROGRAM은 사용하지 않을 경우
김어준의 뉴스공장은 Named Entity에서 해제가 되고
수작업을 거치지 않는 한 김어준은 PERSON으로 태깅되지 않는다.

아래와 같이 문서가 변경될 것이다.

```
김어준의 뉴스공장
```

즉 학습 데이터에서
'김어준'은 태깅이 되기도 하고 되지 않기도 하는 일관성 문제가 야기된다.

그럼 처음부터 50개의 세부 태그를 다 사용하면 어떤가?라고 질문할 수 있다.
NER을 여러 번 테스트한 결과 성능은 label의 개수에 반 비례한다.
그래서 되도록 학습 데이터는 필요한 label만 남기는 것이 필요하다.


학습 데이터가 이미 있다면
수작업으로 규칙을 뽑지 않고
자동으로 규칙을 추출할 수도 있다.

1. 조건 <대상> 
2. <대상> 조건
3. 조건1 <대상> 조건2
4. 조건1 <*> 조건2
5. * <대상> *

그리고 다어절의 경우는 [Aho Corasick](https://ko.wikipedia.org/wiki/%EC%95%84%ED%98%B8_%EC%BD%94%EB%9D%BC%EC%8B%9D_%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)으로 매칭한다.
다만 주의할 점은 어절의 경에 있는지 확인이 필요한다.






