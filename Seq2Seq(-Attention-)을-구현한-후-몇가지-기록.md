Tensorflow로 LSTM기반 Encoder Decoder를 구현하는 것은 가장 핵심이 4줄 정도이다.

* Encoder
```
self.enc_cell = tf.nn.rnn_cell.BasicLSTMCell(self.n_hidden_size)
self.enc_outputs, self.enc_states = tf.nn.dynamic_rnn( self.enc_cell, self.enc_embed, sequence_length=self.seq_length, dtype=tf.float32, time_major=False )
```

* Decoder
```
self.dec_cell = tf.nn.rnn_cell.BasicLSTMCell(self.n_hidden_size)
self.dec_outputs, self.dec_states = tf.nn.dynamic_rnn( self.dec_cell, self.dec_embed, initial_state=self.enc_states, dtype=tf.float32 )
```