source : https://www.k-a.in/transformers.html

```
import torch
import torch.nn as nn
import math
class InputEmbeddings(nn.Module):
    # 생성자는 모델 차원과 어휘 크기를 매개변수로 받습니다.
    def __init__(self, d_model:int, vocab_size:int):
        # 모델의 dim과 vocab 크기를 클래스 속성으로 저장합니다.
        self.d_model = d_model
        self.vocab_size = vocab_size
        # 토큰 인덱스를 d_model 차원 벡터에 매핑하는 임베딩 계층을 생성합니다.
        self.embedding = nn.Embedding(vocab_size,d_model)

    # 입력 x를 처리하는 정방향 패스 방식.
    def forward(self,x):
        # 임베딩을 적용하고곱합니다. 논문에 기술된 대로 분산을 안정적으로 유지합니다.
        return self.embedding(x) * math.sqrt(self.d_model)
````

