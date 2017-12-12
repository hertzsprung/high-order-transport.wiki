The results are somewhat sensitive to the choice of multipliers ('multipliers' are the weights in the weighted least squares fit).  Note that the cubicFit multipliers are calculated automatically (they are usually upwind=1024, downwind=1024, peripherals=1).  I have previously found similar sensitivity to multiplier values in cubicFit.

**upwind=1024, downwind=1024, peripherals=1**

[[https://raw.githubusercontent.com/hertzsprung/high-order-transport/2b1297d3eecdcb2d7c215ccdbb65654b07470326/interim-results/2d-cosBell-comparison.png]]

**upwind=1024, downwind=1, peripherals=1**

[[https://github.com/hertzsprung/high-order-transport/blob/master/interim-results/2d-cosBell-upwind1024-downwind1.png]]

**upwind=4, downwind=1, peripherals=1**

[[https://github.com/hertzsprung/high-order-transport/blob/master/interim-results/2d-cosBell-upwind4-downwind1.png]]

**upwind=4, downwind=4, peripherals=1**

[[https://github.com/hertzsprung/high-order-transport/blob/master/interim-results/2d-cosBell-upwind4-downwind4.png]]

