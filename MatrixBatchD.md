#MatrixBatchD
This is a column-major matrix batch class which does all matrix operations on device in batched behavior
##Example
Coffeescript:
```coffeescript
JC = require( "../JC.js" )
JC.cudaDeviceInit()

batchA = ( new JC.MatrixD( 2, 2, new Float32Array( (num for num in [0...4]) ) ) for i in [0...1] )
batchB = ( new JC.MatrixD( 2, 2, new Float32Array( (num for num in [0...4]) ) ) for i in [0...1] )
batchC = ( new JC.MatrixD( 2, 2, new Float32Array( (num for num in [0...4]) ) ) for i in [0...1] )

matrixWatch = batchC[0]
hostOut = new Float32Array( 4 )
matrixWatch.copyTo( 4, hostOut )
console.log( "Out-put before batch multiply: #{ hostOut }" )

mbdA = new JC.MatrixBatchD( 2, 2, batchA )
mbdB = new JC.MatrixBatchD( 2, 2, batchB )
mbdC = new JC.MatrixBatchD( 2, 2, batchC )
    
mbdA.T().multiplyMatrixBatch( mbdB, mbdC )

matrixWatch.copyTo( 4, hostOut )
console.log( "Out-put batch multiply result: #{ hostOut }" )

JC.cudaDeviceReset()
```

##Constructor
> **MatrixBatchD( m, n, matrices )**

**m** -- Number `<uint32>` of matrices' rows.   
**n** -- Number `<uint32>` of matrices' columns.   
**matrices** -- `<MatrixD>` array consists from same dimension matrices (m x n).

##Properties

**numRow** -- Number `<uint32>` of rows.   
**numCol** -- Number `<uint32>` of columns.  
**transposed** -- Transoposed `<bool>` or not
**count** -- Number `<uint32>` of matrices in `<MatrixBatchD>`
**MatrixDArray** -- `<[MatrixD]>` array consists from same dimension matrices (m x n). You can get i-th matrix result by `MatrixDArray[i].copyTo( n, array )`, or set value by `MatrixDArray[i].copyFrom( n, array )`, or any other operations.

##Methods
- - - 
> **destroy()**

**return** -- undefined

Unlike `<MatrixD>` object, `<MatrixBatchD>` is just a container for many `<MatrixD>` objects, it will not automatically destroy each `<MatrixD>` cache in **MatrixDArray**, it only frees device memory allocated for inner use.

- - - 
> **T()**

**return** -- Transpose each matrix `<MatrixD>` of this.

- - - 
> **multiplyMatrixBatch( mbb, mcb )**

**mbb** *in* -- `<MatrixBatchD>` has corresponding dimensions of matrix to this and same **count** for one-one multiplication.
**mcb** *out* -- `<MatrixBatchD>` has m x n dimensions ( m: this.numRow, n: mbb.numCol )  and same **count** for one-one multiplication. You should prepare it with enough device memory size.
**return** -- **mcb** `

mc\[i\] = ma\[i\](^T) * mb\[i\](^T)
- - - 
> **setZero()**

**return** -- this 

All elements are set to 0



