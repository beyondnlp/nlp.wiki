* Dataset class를 상속 ( nsmc data )
  * len과 getitem을 구현한다.
  * len은 전체 문서수
  * getitem은 slice연산을 지원하기 위한 용도이다.


* Dataset class 상속
```
class MovieDataSet(torch.utils.data.Dataset):
```

* vocab : 키워드를 저장할 dict 변수
* infile : 학습,테스트에 사용할 파일명
```
    def __init__(self, vocab, infile):
        self.vocab = vocab
        self.labels = []
        self.sentences = []

        line_cnt = 0
        with open(infile, "r") as f:
            for line in f:
                line_cnt += 1

        with open(infile, "r") as f:
            for line in f.readlines():
                if line[0] == '#' : continue
                line = line.rstrip()
                term=line.split("\t");
                ids = vocab.encode_as_ids(term[1])
                label=[int(term[2])]

                self.sentences.append( ids )
                self.labels.append( label  )
```

* __len__ : 전체 건수를 가져오기 위한 함수
```
    def __len__(self):
        assert len(self.labels) == len(self.sentences)
        return len(self.labels)
```

* _getitem__ : slice연산을 지원하기 위한 함수
```
    def __getitem__(self, item):
        label = torch.tensor( self.labels[item]    )
        sent  = torch.tensor( self.sentences[item] )
        return ( label, sent )
```

 * batch 단위로 데이터를 꺼내오기 위한 함수

```
def movie_collate_fn(inputs):
    labels, enc_inputs, dec_inputs = list(zip(*inputs))

    enc_inputs = torch.nn.utils.rnn.pad_sequence(enc_inputs, batch_first=True, padding_value=0)
    dec_inputs = torch.nn.utils.rnn.pad_sequence(dec_inputs, batch_first=True, padding_value=0)

    batch = [
        torch.stack(labels, dim=0),
        enc_inputs,
        dec_inputs,
    ]
    return batch
```

 * 개체선언

```
train_dataset = MovieDataSet( vocab, train_file )
test_dataset  = MovieDataSet( vocab, test_file )
```

 * Dataloader에 결합
```
train_loader  = \
torch.utils.data.DataLoader(train_dataset, batch_size=batch_size, shuffle=True, collate_fn=movie_collate_fn)

test_loader   = \
torch.utils.data.DataLoader(test_dataset, batch_size=batch_size, shuffle=False, collate_fn=movie_collate_fn)
```

* 사용 ( train_loader )
```
def train_epoch(config, epoch, model, criterion, optimizer, train_loader):

    for i, value in enumerate(train_loader):

```