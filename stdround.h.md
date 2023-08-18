This is a manual for the stdround.h header file:
<pre>
unsigned long roundd(unsigned long foo, unsigned long val) 
  roundd() returns foo rounded down to the nearest val
  Example: foo is 25 and val is 8
  The nearest integer multiple of 8 to 25 that is less than 25 is 24
  Then the return value will be 24
  
unsigned long roundu(unsigned long foo, unsigned long val)
  roundu() returns foo rounded up to the nearest val
  Example: foo is 200 and val is 3
  The nearest integer multiple of 3 to 200 that is greater than 200 is 201
  Then the return value will be 201
</pre>