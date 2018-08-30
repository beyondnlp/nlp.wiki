* 골빈해커의 3분 딥러닝 ( 63 page 참고 )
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