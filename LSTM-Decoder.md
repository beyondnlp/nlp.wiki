```
    MatrixXd FWinputEmbedding = Map< MatrixXd >( arrEmbedVecFW, m_vecHiddenSize[0], vecWordIdx.size() );
    MatrixXd BWinputEmbedding = Map< MatrixXd >( arrEmbedVecBW, m_vecHiddenSize[0], vecWordIdx.size() );
    for( int lvl = 1; lvl < m_vecHiddenSize.size(); lvl++ ){
        MatrixXd FWcontext = MatrixXd::Zero( m_vecHiddenSize[ lvl ], 1 );
        MatrixXd BWcontext = MatrixXd::Zero( m_vecHiddenSize[ lvl ], 1 );
        MatrixXd FWout = MatrixXd::Zero( m_vecHiddenSize[ lvl ], vecWordIdx.size() + 1 );
        MatrixXd BWout = MatrixXd::Zero( m_vecHiddenSize[ lvl ], vecWordIdx.size() + 1 );
```
        ![inputWeight](https://github.com/beyondnlp/nlp/blob/master/inputWeight.png)
```
        MatrixXd FWinputW = m_arrFwLSTMParams[lvl-1].matrixW.transpose() * FWinputEmbedding;
        MatrixXd BWinputW = m_arrBwLSTMParams[lvl-1].matrixW.transpose() * BWinputEmbedding;
        // Run actual LSTM Cells.
        for( int i = 0; i < vecWordIdx.size() ; i++ ){
```

            ![hiddenWeight](https://github.com/beyondnlp/nlp/blob/master/hiddenWeight.png)
```
            MatrixXd FWhiddenW = m_arrFwLSTMParams[lvl-1].matrixU.transpose() * FWout.block( 0/*[*i, j]*/, i/*[i, *j]*/, m_vecHiddenSize[ lvl ]/*row size*/, 1/*block size*/ );

            FWhiddenW.noalias() += FWinputW.block( 0, i, m_vecHiddenSize[lvl] * 4, 1 ) + m_arrFwLSTMParams[lvl-1].matrixB;

            MatrixXd FWhiddenW_sigmoid = FWhiddenW.block( 0, 0, m_vecHiddenSize[lvl] * 3, 1 );
            MatrixXd FWhiddenW_tanh = FWhiddenW.block( m_vecHiddenSize[lvl] * 3, 0, m_vecHiddenSize[lvl], 1 );
            FWhiddenW_sigmoid.noalias() = FWhiddenW_sigmoid.unaryExpr( &sigmoid );
            FWhiddenW_tanh.noalias() = FWhiddenW_tanh.unaryExpr( &tanh_double );
            FWcontext.noalias() = FWcontext.cwiseProduct( FWhiddenW_sigmoid.block( 0, 0, m_vecHiddenSize[lvl], 1 ) );
            FWcontext.noalias() += FWhiddenW_sigmoid.block( m_vecHiddenSize[lvl], 0, m_vecHiddenSize[lvl], 1 ).cwiseProduct( FWhiddenW_tanh );

            FWout.block( 0, i + 1, m_vecHiddenSize[lvl], 1 ).noalias() = FWhiddenW_sigmoid.block( m_vecHiddenSize[lvl] * 2, 0, m_vecHiddenSize[lvl], 1 ).cwiseProduct( FWcontext.unaryExpr( &tanh_double ) );

            // Backword
            MatrixXd BWhiddenW = m_arrBwLSTMParams[lvl-1].matrixU.transpose() * BWout.block( 0, i, m_vecHiddenSize[ lvl ], 1 );
            BWhiddenW.noalias() += BWinputW.block( 0, i, m_vecHiddenSize[lvl] * 4, 1 ) + m_arrBwLSTMParams[lvl-1].matrixB;

            MatrixXd BWhiddenW_sigmoid = BWhiddenW.block( 0, 0, m_vecHiddenSize[lvl] * 3, 1 );
            MatrixXd BWhiddenW_tanh = BWhiddenW.block( m_vecHiddenSize[lvl] * 3, 0, m_vecHiddenSize[lvl], 1 );
            BWcontext.noalias() = BWcontext.cwiseProduct( BWhiddenW_sigmoid.block( 0, 0, m_vecHiddenSize[lvl], 1 ) );
            BWcontext.noalias() += BWhiddenW_sigmoid.block( m_vecHiddenSize[lvl], 0, m_vecHiddenSize[lvl], 1 ).cwiseProduct( BWhiddenW_tanh );
            BWout.block( 0, i + 1, m_vecHiddenSize[lvl], 1 ).noalias() = BWhiddenW_sigmoid.block( m_vecHiddenSize[lvl] * 2, 0, m_vecHiddenSize[lvl], 1 ).cwiseProduct( BWcontext.unaryExpr( &tanh_double ) );

        }

        FWinputEmbedding.noalias() = FWout.block( 0, 1, m_vecHiddenSize[lvl], vecWordIdx.size() );
        BWinputEmbedding.noalias() = BWout.block( 0, 1, m_vecHiddenSize[lvl], vecWordIdx.size() );
    }


![LSTM](https://github.com/beyondnlp/nlp/blob/master/LSTM.png)


![it*gt ](https://github.com/beyondnlp/nlp/blob/master/it*gt.png)

![ht](https://github.com/beyondnlp/nlp/blob/master/ht.png)

![ft*ct](https://github.com/beyondnlp/nlp/blob/master/ft*ct.png)
