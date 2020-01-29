# The Lightweight Templated Vector Library

welcome aboard! here's a paddle, now row.

## usage

here is a sample of using the vectors:
```
tvec3<float> I(0,0,-1);
tvec3<float> N, dPdu, dPdv;
N = dPdu.cross(dPdv).normalized();
float IdotN = I.dot(N);
```
## notes
let's see now.... hmm.
um,
tvec3 has 2 normalization functions. One leaves the vector unaffected, but returns a normalized vector:

``` A = B.normalized() ```

this would leave B unaffected

``` B.normalize() ```

will normalize the vector B in place.  

astyle might make the code slightly more legible
```
mkdir legible
cp src/*.h legible/
astyle -n -F -p -xg -k3 -xB -xD -r "./legible/*.h" 
```
but the dense, terse style will remain in this repo.
 