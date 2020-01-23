# templated matrices of size 4 by 4 tools

## constructors:
type| usage
---|---
simple | ``` tmat4<float> A; ```
set entries to a scalar | ``` tmat4<float> B(3.14); ```
set equal to another matrix | ``` tmat4<float> C(B); ```

## Assignment operators:
type| usage
---|---
set a single index to a scalar | ``` A[3] = 3.141; ```
set a row, column index to a scalar | ``` A(1,3) = 2.718; ```
set a matrix equal to another | ``` D = A; ```
set a matrix equal to itself minus another | ``` E -= A; ```
set a matrix equal to itself plus another | ``` F += A; ```
set a matrix equal to itself times a scalar | ``` G *= 2; ```
set a matrix equal to itself divided by a scalar | ``` H /= 2; ```

## Matrix to Scalar operators:
type| usage
---|---
matrix times scalar | ``` B = A * .5; ```
matrix divided by scalar | ``` C = A / 2; ```

## Matrix to Vector operators:
type| usage
---|---
vector equals matrix times vector | ``` VB = A * VA; ```

## Matrix to Matrix operators:
type| usage
---|---
matrix plus matrix | ``` A = B + C; ```
matrix times matrix | ``` E = A * B; ```

## Equality functions:
type| usage
---|---
matrix is equal to matrix | ``` if(A==B)cout<<"good result"<<endl; ```
matrix not equal to matrix | ``` if(A!=B)cout<<"bad result"<<endl; ```

## Utility functions:
type| usage
---|---
set to identity | ``` A.identity(); ```
transpose | ``` B.transpose(); ```
determinant | ``` float det = C.determinant(); ```
inverse | ``` E = D.inverse(); ```
adjoint | ``` E = D.adjoint(); ```