#Solvers
Linear system solution including matrix decomposition, matrix inverse .etc.

##Examples
Coffeescript
```coffeescript

JC = require( "../JC.js" )
JC.cudaDeviceInit()

#  Solve linear system Ax = b ,here x and b are matrix consists of two column vectors
#  it's like solve two individually, Ax_1 = b_1 and Ax_2 = b_2
#  | 0  2 |  \/      | 4  8  |
#  | 1  3 |  /\   =  | 7  15 |
matB = new JC.MatrixD( 2, 2, new Float32Array( [4, 7, 8, 15] ) )
matA = new JC.MatrixD( 2, 2, new Float32Array( [0, 1, 2, 3] ) )

infoArrayh = new Int32Array( 1 ) # Output LU success(infoArrayh[i] == 0) or not (because of singular matrix)
batchA = new JC.MatrixBatchD( 2, 2, [matA] ) # One matrix batch
batchB = new JC.MatrixBatchD( 2, 2, [matB] )

# Result X will put back into batchA, batchB is unchanged and infoArrayh indicates 
JC.linearSolveLUBatched( batchA, batchB, infoArrayh ) 


hostOut = new Float32Array( 4 )
matB.copyTo( 4, hostOut )
console.log( "Out-put before batch multiply: #{ hostOut }" )
console.log( "Out-put before batch multiply: #{ infoArrayh }" )

```