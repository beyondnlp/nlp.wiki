* 골빈해커의 3분 딥러닝
https://books.google.co.kr/books?id=GXg3DwAAQBAJ&pg=PA213&lpg=PA213&dq=cross+entropy+%EA%B3%A8%EB%B9%88%ED%95%B4%EC%BB%A4&source=bl&ots=D6OTcV3x-C&sig=cOsIs23raypoztT4mIjgFRfh2lI&hl=ko&sa=X&ved=2ahUKEwid8bCUzJPdAhWWd94KHdajBfcQ6AEwAXoECAkQAQ#v=onepage&q=cross%20entropy%20%EA%B3%A8%EB%B9%88%ED%95%B4%EC%BB%A4&f=false

```
정답(Y)이 아래와 같고
[[ 1 0 0 ], [ 0 0 1 ]]
>>> Y=[[1,0,0],[0,0,1]]

모델(Model)에서 나온 값이
[[ 0.7 0.2 0.1 ],[0.2 0.3 0.5 ]]처럼 나오면
>> model=[0.7,0.2,0.1],[0.2,0.3.0.5]]
이 두 값을 이용하여  CROSS ENTROPY를 계산할수 있다.

정답에 모델의 결과에 tf.log(model)취한 값을 곱한다.
>>> log_model=tf.log(model)
>>> sess=tf.Session()
>>> sess.run(output)
array([[-0.35667497, -1.609438  , -2.3025851 ],
       [-1.609438  , -1.2039728 , -0.6931472 ]], dtype=float32)


Y * tf.log(Model)
이제는 각 행별로 더하면 된다( reduce_sum(axis=1) )
>>> output=Y*log_model
>>> sess.run(output)
array([[-0.35667497, -0.        , -0.        ],
       [-0.        , -0.        , -0.6931472 ]], dtype=float32)

>>> a=tf.reduce_mean(output,1)
>>> sess.run(a)

array([-0.11889166, -0.23104906], dtype=float32)

```