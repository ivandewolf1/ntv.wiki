# templated vectors of 3 dimensions

## constructors:
simple
``` tvec3<float> A; ```
initialized with X, Y, Z values
``` tvec3<float> B(.1,.2,.3); ```
initialized with a single value for X, Y, and Z
``` tvec3<float> C(.4); ```
  tvec3<float> D(B);
  cout <<A<<", "<<B<<", "<<C<<", "<<D<<endl;
 //-------------------------------------
   cout<<"\nAssignment operators:"<<endl;
  A = 1.2345;
  B = C;
  cout <<A<<", "<<B<<", "<<C<<endl;
  A = 1;
  B= .1;
  A += B;
  cout <<A<<", "<<B<<endl;
  A -= B;
  cout <<A<<", "<<B<<endl;
  A *= 2;
  B /= 2;
  C = 3;
  C[1] = .3;
  D.set(10,9,8);
  cout <<A<<", "<<B<<", "<<C<<", "<<D<<endl;
 //-------------------------------------
   cout<<"\nvector to vector operators:"<<endl;
  A = B = C = D = .25;
  A = B + C;
  B = A - D;
  C = A * B;
  D = A / B;
  tvec3<float> E;
  E = -D;
  cout <<A<<", "<<B<<", "<<C<<", "<<D<<", "<<E<<endl;
 //-------------------------------------
   cout<<"\nvector to digit operators:"<<endl;
  A = B = C = D = E =1.5;
  A = C + .1;
  B = .1 + C;
  C = A - -1;
  D = .1 - A;
  cout <<A<<", "<<B<<", "<<C<<", "<<D<<endl;
  A = B = C = D = E =1.5;
  A = C * 2;
  B = 2 * C;
  C = E / 2;
  D = 2 / E;
  cout <<A<<", "<<B<<", "<<C<<", "<<D<<endl;
  //-------------------------------------
  cout<<"\nequality:"<<endl;
  A = B = C = 1;
  D = E = 2;
  if(A==B)cout<<"a == b"<<endl;
  if(A==E)cout<<"SHOULD NOT PRINT"<<endl;
  if(A!=E)cout<<"a != e"<<endl;
  if(A!=B)cout<<"SHOULD NOT PRINT"<<endl;
  //-------------------------------------
  cout<<"\nutility functions:"<<endl;
  A = 1;
  B = A.normalized() * 2;
  cout<<A<<" "<< B.length2()<<" and "<<B.length()<<endl;
  A.normalize();
  cout<<A<<endl;
  A = 1;
  B = 1;
  B[1] = .5;
  C = A.cross(B);
  // dot should be 2.5, cross should be (.5,0,-.5)
  cout <<"dot: "<<A.dot(B)<<" cross:"<<C<<endl;
