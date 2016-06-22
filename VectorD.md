#VectorD
This is a vector class which does all vector operations on device

##Example
Coffeescript:
```coffeescript
JC = require( "JC.js" )
JC.cudaDeviceInit()

len = 100
v1h = new Float32Array( ( Math.random() for num in [0...len] ) )
v2h = new Float32Array( ( Math.random() for num in [0...len] ) )

vAd = new JC.VectorD( v1h.length, v1h ) # Direct assign value to device memory
vBd = new JC.VectorD( len )    # Reserve device memory
# Host -> Device
vBd.copyFrom( len, v2h ) # Copy value to device memory
vAd.add( vBd ).multiplyScalar( 5 )
result = vAd.dot( vBd )
console.log( Dot(5*(vAd + vBd), vBd) == #{ result } )
console.log( Euclidean Norm vAd == #{ vAd.norm() } )

gpuResult = new Float32Array( v1h.length * v2h.length ) # Reserve host memory for output
matd = new JC.MatrixD( v1h.length, v2h.length ) # Reserve device memory
vAd.tensor( vBd, matd )
# Device -> Host
matd.copyTo( matd.numCol * matd.numRow, gpuResult )
console.log( Tensor product result == #{ gpuResult } )

JC.cudaDeviceReset()
```
##Constructor
> **VectorD( n, elements=undefined )**

**n** -- Number `<uint32>` of dimension / Number of elements. 
**elements** -- If undefined, it will create and assigned with uninitialized device memory which size is n x sizeof(`<float32>`) in bytes. And elements also can be a n-length `<Float32Array>` with pre-initialized value, it will do the same "create device memory" thing before copy the value to the internal `<DeviceFloat32Array>` maintained by `<VectorD>`.

##Properties

**length** -- Number `<uint32>` of dimension / Number of elements.  
**elements** -- `<DeviceFloat32Array>` which maintains elements' value on device memory.

##Methods
- - - 
> **destroy()**

**return** -- undefined

Although device memory will be freed after destruction of `<VectorD>` object, it is recommanded to destroy explicitly for better control and performance.
- - - 
> **copy( v )**

**v** -- Another `<VectorD>` object of same dimensions.  
**return** -- this

Copy value from v's device memory to this device memory
- - - 
> **copyFrom( n, array )**

**n** -- Number `<uint32>` of first n-dimensions, 0 < n < this.length and 0 < n < array.length.  
**array** -- `<Float32Array>` which contains values for `<VectorD>` to copy from.  
**return** -- this

Copy first n elements value from host memory to this device memory.
- - - 
> **copyTo( n, array )**

**n** -- Number `<uint32>` of first n-dimensions, 0 < n < this.length and 0 < n < array.length.  
**array** -- `<Float32Array>` which has enough space for `<VectorD>` to copy to.  
**return** -- this

Contrast to method **copyFrom**
- - - 
> **add( v )**

**v** -- Another `<VectorD>` object of same dimensions.  
**return** -- this

vAd = vAd + vBd. ( Prefix 'v' stands for vector, suffix 'd' stands for device )
- - - 
> **dot( v )**

**v** -- Another `<VectorD>` object of same dimensions.  
**return** -- Value `<Number>` of dot product
- - - 
> **norm()**

**return** -- Value `<Number>` of Euclidean Norm
- - - 
> **normSq()**

**return** -- Value `<Number>` of Square Euclidean Norm ( norm * norm )
- - - 
> **multiplyScalar( s )**

**s** -- Scalar `<Number>` multiply every element.  
**return** -- this

vd = vd * s
- - - 
> **tensor( v, m )**

**v** -- Another `<VectorD>` object of n dimensions.  
**m** -- `<MatrixD>` object of m x n dimensions.( Here's 'm' stands for number of this vector's dimensions )  
**return** -- **m** `<MatrixD>`

matd(m x n) = vAd(m) * vBd^T(n) ( Suppose vector is laied in column )
- - - 
> **setZero()**

**return** -- this 

All elements are set to 0