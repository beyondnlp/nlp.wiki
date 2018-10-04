
![inputWeight](https://github.com/beyondnlp/nlp/blob/master/inputWeight.png)
```
        MatrixXd FWinputW = m_arrFwLSTMParams[lvl-1].matrixW.transpose() * FWinputEmbedding;
        MatrixXd BWinputW = m_arrBwLSTMParams[lvl-1].matrixW.transpose() * BWinputEmbedding;
        // Run actual LSTM Cells.
        
```

![hiddenWeight](https://github.com/beyondnlp/nlp/blob/master/hiddenWeight.png)
```
      for( int i = 0; i < vecWordIdx.size() ; i++ ){
            MatrixXd FWhiddenW = m_arrFwLSTMParams[lvl-1].matrixU.transpose() * FWout.block( 0/*[*i, j]*/, i/*[i, *j]*/, m_vecHiddenSize[ lvl ]/*row size*/, 1/*block size*/ );

            FWhiddenW.noalias() += FWinputW.block( 0, i, m_vecHiddenSize[lvl] * 4, 1 ) + m_arrFwLSTMParams[lvl-1].matrixB;

            MatrixXd FWhiddenW_sigmoid = FWhiddenW.block( 0, 0, m_vecHiddenSize[lvl] * 3, 1 );
            MatrixXd FWhiddenW_tanh = FWhiddenW.block( m_vecHiddenSize[lvl] * 3, 0, m_vecHiddenSize[lvl], 1 );
            FWhiddenW_sigmoid.noalias() = FWhiddenW_sigmoid.unaryExpr( &sigmoid );
            FWhiddenW_tanh.noalias() = FWhiddenW_tanh.unaryExpr( &tanh_double );
            FWcontext.noalias() = FWcontext.cwiseProduct( FWhiddenW_sigmoid.block( 0, 0, m_vecHiddenSize[lvl], 1 ) );
            FWcontext.noalias() += FWhiddenW_sigmoid.block( m_vecHiddenSize[lvl], 0, m_vecHiddenSize[lvl], 1 ).cwiseProduct( FWhiddenW_tanh );

            FWout.block( 0, i + 1, m_vecHiddenSize[lvl], 1 ).noalias() = FWhiddenW_sigmoid.block( m_vecHiddenSize[lvl] * 2, 0, m_vecHiddenSize[lvl], 1 ).cwiseProduct( FWcontext.unaryExpr( &tanh_double ) );

            


![LSTM](https://github.com/beyondnlp/nlp/blob/master/LSTM.png)


![it*gt ](https://github.com/beyondnlp/nlp/blob/master/it*gt.png)

![ht](https://github.com/beyondnlp/nlp/blob/master/ht.png)

![ft*ct](https://github.com/beyondnlp/nlp/blob/master/ft*ct.png)
