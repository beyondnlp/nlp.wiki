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

* tensorflow selu + dropout
```
def applyseludropout( tensor, keep_prob ):
    # Create mask.
    mask = tf.cast( tf.cast( tf.random_uniform( tf.shape( tensor ), 1 - keep_prob, 2 - keep_prob ), tf.int32 ), tf.float32 ) # 0: Remain, 1 : replace value.

    # apply mask.
    remain_val = tf.multiply( tf.subtract( 1.0, mask ), tensor )
    update_val = tf.multiply( alpha_dropout_val, mask )
    mask_applied  = tf.add( remain_val, update_val )

    # Affine Trans params.
    prod = keep_prob + np.power( alpha_dropout_val, 2.0 ) * keep_prob  * ( 1.0 - keep_prob )
    a = np.power( prod, -0.5 )
    b = -a * alpha_dropout_val * ( 1.0 - keep_prob )

    # Apply affine transformation.
    return tf.add( tf.multiply( a, mask_applied ), b )
```