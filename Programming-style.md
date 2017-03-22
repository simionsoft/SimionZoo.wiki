# C++ code

* Brackets go in a new line:
  This is ok:

`    if(x>0)`
    `{`
      `x--;`
    `}`
    `else x++;`

  But this is not:

`    if(x>0) {`
    `for(int i=0; i<x; i++){`
    `printf("%d",i);`
    `}`
    `}`

* Member variables are prefixed "m_", and pointers are appended "m_p" or "p" (depending whether they are a class member variable or not)
* Class names start with a capital C and each word within the name is capitalized: CTimeLine, CGaussianNoise, ...

# C# code

* Private variables not exposed to other classes are appended "m_", whereas public variables are not
* Class names start with a capital and the first character from each word within the name is capitalized: HerdAgent, Shepherd
* Variable names start with a low-case letter and the first character from each word within is capitalized. A valid declaration would be: _HerdAgent herdAgent_, where the former is the name of the class and the latter is the name of the variable.
    