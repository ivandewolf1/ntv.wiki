# templated matrix of size 3 by 3 tools

## constructors:
type| usage
---|---
simple | ``` tmat3<float> A; ```
initialized with another tmat3 | ``` tmat3<float> B(A); ```

## Assignment operators:
type | usage
---|---
every element set to a float | ``` A[7] = 3.141; ```
an entry at row, column set to a float | ``` A(1,2) = 2.718; ```
a matrix set to another | ``` B = A; ```
a matrix set to itself minus another | ``` C -= A; ```
a matrix set to itself plus another | ``` D += A; ```
a matrix set to its entries times a scalar | ``` A *= 2; ```
a matrix set to its entries divided by scalar | ``` B /= 2; ```

## Matrix to Scalar Operators:
type | usage
---|---
matrix times a scalar | ``` B = A * .5; ```
matrix divided by scalar | ``` C = A / 2; ```

## Matrix to Vector Operators:
type | usage
---|---
vector equals matrix3 times vector | ``` VB = A * VA; ```

## Matrix to Vector Operators:
type | usage
---|---
matrix equals matrix plus matrix | ``` A = B + C; ```
matrix equals matrix times matrix | ``` E = A * B; ```

## Equality functions:
type | usage
---|---
is equal to | ``` if(A==B)cout<<"good result"<<endl; ```
not equal to | ``` if(A!=B)cout<<"bad result"<<endl; ```

## Accessor functions:
type | usage
---|---
set the rows equal to 3 vectors | ``` A.set(VA,VB,VC); ```
set a row equal to a vector | ``` B.setRow(1, VB); ```
set a vector equal to a row | ``` VA = A.getRow(2); ```

## Utility functions:
type | usage
---|---
identity | ```  B.identity(); ```
rotate | ``` C.rotate(axis, (45.0*M_PI/180.0)); ```
transpose | ``` A.transpose(); ```
determinant | ``` float det =  D.determinant(); ```