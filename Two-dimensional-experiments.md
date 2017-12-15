The results are somewhat sensitive to the choice of multipliers ('multipliers' are the weights in the weighted least squares fit).  Note that the cubicFit multipliers are calculated automatically (they are usually upwind=1024, downwind=1024, peripherals=1).  I have previously found similar sensitivity to multiplier values in cubicFit.

**cubicFit**

#time mag RMS inf sum variance min max                                          
50 0.00251578 0.0139844 0.1937 -8.07314e-10 0.000195564 -0.1937 0.181624

**upwind=1024, downwind=1024, peripherals=1**

#time mag RMS inf sum variance min max                                          
50 0.00310147 0.0186528 0.300074 1.00571e-06 0.000347928 -0.300074 0.248088

[[https://raw.githubusercontent.com/hertzsprung/high-order-transport/2b1297d3eecdcb2d7c215ccdbb65654b07470326/interim-results/2d-cosBell-comparison.png]]

**upwind=1024, downwind=1, peripherals=1**

#time mag RMS inf sum variance min max                                          
50 0.00237154 0.0142679 0.246548 1.00573e-06 0.000203573 -0.246548 0.161116

[[https://github.com/hertzsprung/high-order-transport/blob/master/interim-results/2d-cosBell-upwind1024-downwind1.png]]

**upwind=4, downwind=1, peripherals=1**

#time mag RMS inf sum variance min max                                          
50 0.00236738 0.0136323 0.21503 1.0057e-06 0.000185839 -0.21503 0.178452

[[https://github.com/hertzsprung/high-order-transport/blob/master/interim-results/2d-cosBell-upwind4-downwind1.png]]

**upwind=4, downwind=4, peripherals=1**

#time mag RMS inf sum variance min max
50 0.00204338 0.0129545 0.216964 1.00571e-06 0.000167818 -0.216964 0.171484  

[[https://github.com/hertzsprung/high-order-transport/blob/master/interim-results/2d-cosBell-upwind4-downwind4.png]]

## Gaussians

[[https://github.com/hertzsprung/high-order-transport/blob/master/interim-results/2d-gaussian-comparison.png]]

Convergence is still 2nd order for highOrderFit. Absolute errors are slightly worse using highOrderFit with u=1024,d=1024 multipliers compared to cubicFit.

[[https://github.com/hertzsprung/high-order-transport/blob/master/interim-results/2d-gaussian-convergence.png]]

