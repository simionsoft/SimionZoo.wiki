# Programming style

## C++ code

* Braces go in a new line, unless the content is so small that it's not worth the extra line. In any case, if the opening brace is in the same line as the instruction (for, if...), the closing one should too be in the same line.
* Member variables are prefixed "m_", and pointers are appended "m_p" or "p" (depending whether they are a class member variable or not).
* Class names start with a capital C and each word within the name is capitalized: CTimeLine, CGaussianNoise, ...

## C# code

* Braces go in a new line, unless the content is so small that it's not worth the extra line. In the case of properties, because they can have very little code and a lot of braces, it is acceptable to make exceptions if readability is improved.
* Private variables not exposed to other classes are appended "m_", whereas public variables are not.
* Class names start with a capital and the first character from each word within the name is capitalized: HerdAgent, Shepherd
* Variable names start with a low-case letter and the first character from each word within is capitalized. A valid declaration would be: _HerdAgent herdAgent_, where the former is the name of the class and the latter is the name of the variable.