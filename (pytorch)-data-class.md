* Dataset class를 상속 ( nsmc data )
  * len과 getitem을 구현한다.
  * len은 전체 문서수
  * getitem은 slice연산을 지원하기 위한 용도이다.


<pre>
<code>  
class MovieDataSet(torch.utils.data.Dataset):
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


    def __len__(self):
        assert len(self.labels) == len(self.sentences)
        return len(self.labels)

    def __getitem__(self, item):
        label = torch.tensor( self.labels[item]    )
        sent  = torch.tensor( self.sentences[item] )
        bos   = torch.tensor( [self.vocab.piece_to_id( "[BOS]" )]  )
        return ( label, sent, bos )

</code>
</pre>


<pre>
<code>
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
</code>
</pre>


 * 개체선언

<pre>
<code>
train_dataset = MovieDataSet( vocab, train_file )
test_dataset  = MovieDataSet( vocab, test_file )

 * Dataloader에 결합
train_loader  = torch.utils.data.DataLoader(train_dataset, batch_size=batch_size, shuffle=True, 
collate_fn=movie_collate_fn)
test_loader   = torch.utils.data.DataLoader(test_dataset, batch_size=batch_size, shuffle=False, collate_fn=movie_collate_fn)
</code>
</pre>

* 사용 ( train_loader )
<pre>
<code>
def train_epoch(config, epoch, model, criterion, optimizer, train_loader):
    losses = []
    model.train()

    for i, value in enumerate(train_loader):

</code>
</pre>
