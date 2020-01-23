# templated vectors of 3 dimensions

## constructors:
type| usage
---|---
simple | ``` tvec3<float> A; ```
initialized with X Y Z values | ``` tvec3<float> B(.1,.2,.3); ```
initialized with a single value for X Y and Z | ``` tvec3<float> C(.4); ```
initialized with an existing tvec | ``` tvec3<float> D(B); ```

## Assignment operators:
type | usage
---|---
assign a single value to X Y and Z | ``` A = 1.2345; ```
assign the values to equal an existing vector | ``` B = C; ```
assign the sum of 2 vectors | ``` A += B; ```
assign the difference of 2 vectors | ``` A -= B; ```
assign the multiple of a vector and scalar | ``` A *= 2; ```
assign a vectors and scalar divided | ``` B /= 2; ```
assign the multiple of 2 vectors | ``` A *= B; ```
assign 2 vectors divided | ``` B /= A; ```
assign X Y and Z to a single value | ``` C = 3; ```
assign a single value to X, Y, or Z | ```C[1] = .3; ```
assign a vlue to X, Y, and Z | ``` D.set(10,9,8); ```
## vector to vector operators
type | usage
---|---
addition | ``` A = B + C; ```
subtraction | ``` B = A - D; ```
multiplication | ``` C = A * B; ```
division | ``` D = A / B; ```
unary minus | ``` E = -D; ```
## vector to digit operators
type | usage
---|---
addition | ``` A = C + .1; ```
subtraction | ``` C = A - 3; ```
multiplication | ``` A = C * 2; ```
division | ``` C = E / 2; ```
## equality
type | usage
---|---
equals | ``` A==B ```
not equals | ``` A!=E ```
## utility functions
type | usage
---|---
return the squared magnitude | ``` A.length2() ```
return the magnitude | ``` A.length() ```
return normalized vector | ``` B = A.normalized() ```
normalize vector data | ``` A.normalize(); ```
cross product of 2 vectors | ``` C = A.cross(B); ```
dot product of 2 vectors | ``` A.dot(B); ```
linear interpolation of 2 vectors | ``` A.lerp(B,.333) ```
