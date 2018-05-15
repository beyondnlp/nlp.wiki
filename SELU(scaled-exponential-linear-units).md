* written c
```
double selu_alpha = 1.6732632423543772848170429916717;
double selu_lamb = 1.0507009873554804934193349852946;
double selu( const double x )
{
     double v = x;
    if( v < 0 )
    {
        v = selu_alpha * ( exp( v ) - 1 );
    }
    return v * selu_lamb;
}
```

* tensorflow
```
def applyselu( tensor ):
    relu = tf.nn.relu( tensor ) # >0: x, <0: 0
    neg_relu = tf.subtract( tensor, relu )  # >0: 0, <0: x
    selu_neg = tf.subtract( tf.multiply( alpha, tf.exp( neg_relu ) ), alpha )   # 0 goes to 0
    return tf.multiply( lamb, tf.add( relu, selu_neg ) )
```
