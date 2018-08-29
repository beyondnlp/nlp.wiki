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

위와 같은 상황에서 다음과 같은 문제가 발생한다.

문장에 '김어준의 파파이스'는 ETC_PROGRAM으로 태깅이 돼 있는데
나는 ETC_PROGRAM은 사용하지 않을 경우
김어준의 파파이스는 Named Entity에서 해제가 되고
수작업을 거치지 않는한 김어준은 PERSON으로 태깅되지 않는다.

즉 학습 데이터에서
'김어준'은 태깅이 되기도 하고 되지 않기도 하는 일관성 문제가 야기된다.

그럼 처음부터 50개의 세부 태그를 다 사용하면 어떤가? 라고 질문할수 있다.
NER을 여러번 테스트한 결과 성능은 label의 갯수에 반비례한다.
그래서 되도록 학습 데이터는 필요한 label만 남기는 것이 필요하다.


학습 데이터가 이미 있다면
수작업으로 규칙을 뽑지 않고
자동으로 규칙을 추출할수도 있다.

1. 조건 <대상> 
2. <대상> 조건
3. 조건1 <대상> 조건2
4. 조건1 <*> 조건2
5. * <대상> *

그리고 다어절의 경우는 [Aho Corasick](https://ko.wikipedia.org/wiki/%EC%95%84%ED%98%B8_%EC%BD%94%EB%9D%BC%EC%8B%9D_%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98)으로 매칭한다.
다만 주의할 점은 어절의 경에 있는지 확인이 필요한다.






