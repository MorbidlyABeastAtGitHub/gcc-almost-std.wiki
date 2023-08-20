This is the manual for the tetrate.h header file:
<pre>
tetrate.h:

long double tetrate (long double foo, long double exp)
  tetrate() returns foo to the tetration of exp
  Example: foo is 3 and exp is 2
  This is what it would like like mathematically:
        foo))
     (foo^
  (foo^
  The math is done from top-to-bottom
  foo is grown exponentially two times, against itself
  Output: 7625597484987 or 7.62559748499e+12
</pre>