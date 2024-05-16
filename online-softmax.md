
![image](https://github.com/beyondnlp/nlp/assets/8263078/ec379f1c-d1ab-4aae-bacc-b9b9ac56cfe7)
https://github.com/karpathy/llama2.c/blob/b3c4b6c3c4bbff42e5211293280307019368ccb5/run.c#L197

위 코드는 karpathy가 만든 llama2.c 코드 중 softmax를 구현부입니다.
```
void softmax(float* x, int size) {
    // find max value (for numerical stability)
    float max_val = x[0];
    for (int i = 1; i < size; i++) {
        if (x[i] > max_val) {
            max_val = x[i];
        }
    }
    // exp and sum
    float sum = 0.0f;
    for (int i = 0; i < size; i++) {
        x[i] = expf(x[i] - max_val);
        sum += x[i];
    }
    // normalize
    for (int i = 0; i < size; i++) {
        x[i] /= sum;
    }
}
```




softmax는 모든 숫자를 확률 벡터로 변환하기 위해 사용됩니다.
입력 벡터를 모두 지수로 계산을 합니다.
그런 다음 전체합으로 각 벡터를 나누는 것으로 값을 계산할수 있습니다.

```
def EXP( b ):
    alpha=2.7182818284590452353602874713526624977 # =e^1
    return alpha ** b

def softmax_normal(x):
    exp_x=[]
    for nx in x:
        e1=EXP( nx )
        exp_x.append( e1 )
    sum_exp_x = 1e-10
    for i in exp_x: sum_exp_x = sum_exp_x + i
    y=[]
    for es in exp_x: y.append(es/sum_exp_x)
    return y
```

softmax_normal()함수는 가장 기본이 되는 구현 방법입니다.


아래는 지수함수의 특성으로 인해 overflow나 underflow를 막기 위해

분모가 되는 sum_exp_x에 1e-10와 같은 작은 값을 더하고 overflow를 막기 위해 벡터중 가장큰 값을 나누게 됩니다. 
[https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/Exp.svg/2560px-Exp.svg.png](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c6/Exp.svg/2560px-Exp.svg.png)

```
def softmax_max(x):

    max_one = -math.inf
    for nx in x:
        if nx > max_one : max_one = nx

    exp_x=[]
    for nx in x:
        new_nx = nx-max_one
        e1=EXP( new_nx )
        exp_x.append( e1 )
    sum_exp_x = 1e-10
    for i in exp_x: sum_exp_x = sum_exp_x + i
    print('[max]\tsum_exp_x', sum_exp_x)
    y=[]
    for es in exp_x: y.append(es/sum_exp_x)
    return y

```


위에 설명한 softmax_max의 경우 max value를 찾기 위해 벡터를 한번 순회하게 되는데
계산 속도를 빠르게 하기 위해
아래와 같이 for loop를 하나 제거한 버전이 flash attention과 같은 속도 최적화에 사용이 됩니다.
```
def softmax_online(x):
    N = len(x)

    # Initialize variables
    m = [-1] * N
    d = [0] * N
    y = [0] * N

    old_max = -math.inf
    new_max = -math.inf
    exp_sum_x = 0;
    for i in range(N):
        new_max = get_max( old_max, x[i] )
        a=EXP( old_max - new_max )
        b=EXP( x[i] - new_max )
        exp_sum_x = exp_sum_x * a + b
        old_max = new_max

    for i in range(N): y[i] = EXP( x[i] - old_max ) / exp_sum_x;

    return y
```
- old_max - new_max는 0이상의 값을 가진다.( new_max는 old_max보다 항상 크기 때문에 )
- 즉 a는 exp(0이상의값)=1 이상의 값이 된다.
- a가 1이면 이전 값에 b의 값만 exp_sum_x에 더해지는 상황
- exp(3) * exp(2) = exp(5)