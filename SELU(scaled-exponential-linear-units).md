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
