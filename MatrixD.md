#MatrixD
This is a column-major matrix class which does all matrix operations on device

##Example
Coffeescript:
```coffeescript
JC = require( "JC.js" )
JC.cudaDeviceInit()

len = 100
v1h = new Float32Array( ( Math.random() for num in [0...len * len] ) )
matAd = new JC.MatrixD( len, len, v1h ) # Direct assign value to device memory
matAd.multiplyScalar( Math.random() )

v2h = new Float32Array( ( Math.random() for num in [0...len] ) )
vBd = new JC.VectorD( v2h.length, v2h )
vCd = new JC.VectorD( len )
matAd.T().multiplyVector( vBd, vCd )

matBd = new JC.MatrixD( len, len ).copy( matAd )
matCd = new JC.MatrixD( len, len ) # Reserve device memory for output
matAd.multiplyMatrix( matBd.T(), matCd )

# Device -> Host
gpuResult = new Float32Array( len * len ) # Reserve host memory for output
matCd.copyTo( matCd.numCol * matCd.numRow, gpuResult  )
console.log( matCd = matAd * matBd^T == #{ gpuResult } )

JC.cudaDeviceReset()
```
##Constructor
> **MatrixD( m, n, elements=undefined )**

**m** -- Number `<uint32>` of rows.   
**n** -- Number `<uint32>` of columns.   
**elements** -- If undefined, it will create and assigned with uninitialized device memory which size is m x n x sizeof(`<float32>`) in bytes. And elements also can be a m x n-length `<Float32Array>` with pre-initialized value in column-major, it will do the same "create device memory" thing before copy the value to the internal `<DeviceFloat32Array>` maintained by `<MatrixD>`.

##Properties

**numRow** -- Number `<uint32>` of rows.   
**numCol** -- Number `<uint32>` of columns.  
**transposed** -- If transposed `<bool>`, and it's worth taking notice that transposed matrix doesn't change the alignment of **elements** `<DeviceFloat32Array>`  
**elements** -- `<DeviceFloat32Array>` which maintains elements' value on device memory in column-major.

##Methods
- - - 
> **destroy()**

**return** -- undefined

Although device memory will be freed after destruction of `<MatrixD>` object, it is recommanded to destroy explicitly for better control and performance.
- - - 
> **copy( m )**

**m** -- Another `<MatrixD>` object of same dimensions.  
**return** -- this

Copy value from m's device memory to this device memory
- - - 
> **copyFrom( n, array )** *Maybe changed soon*

**n** -- Number `<uint32>` of first n-elements in **elements** ( column by column ), 0 < n <  **numRow** * **numCol** and 0 < n < array.length.  
**array** -- `<Float32Array>` which contains values for `<MatrixD>` to copy from.  
**return** -- this

Copy first n elements value from host memory to this device memory.
- - - 
> **copyTo( n, array )** *Maybe changed soon*

**n** -- Number `<uint32>` of first n-elements in **elements** ( column by column ), 0 < n <  **numRow** * **numCol** and 0 < n < array.length.  
**array** -- `<Float32Array>` which has enough space for `<MatrixD>` to copy to.  
**return** -- this

Contrast to method **copyFrom**
- - - 
> **T()**

**return** -- Transpose matrix `<MatrixD>` of this.

- - - 
> **multiplyScalar( s )**

**s** -- Scalar `<Number>` multiply every element.  
**return** -- this
- - - 
> **multiplyMatrix( mb, mc )**

**mb** *in* -- `<MatrixD>` has number of rows equals to this matrix's columns' number  
**mc** *out* -- `<MatrixD>` has m x n dimensions ( m: this.numRow, n: mb.numCol )  
**return** -- **mc** `

mc = ma(^T) * mb(^T)
- - - 
> **multiplyVector( va, vb )**

**va** *in* -- `<VectorD>` has length of this.numCol  
**vb** *out* -- `<VectorD>` has length of this.numRow  
**return** -- **vb**

vb = mat(^T) * va
- - - 
> **add( mb, mc )**

**mb** *in* -- `<MatrixD>` has same dimensions as this  
**mc** *out* -- `<MatrixD>` has same dimensions as this  
**return** -- **mc** `

mc = ma(^T)  + mb(^T) 
- - - 
> **setZero()**

**return** -- this 

All elements are set to 0




