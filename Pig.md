## Flatten: 
 Example 1:  Test: {group: (X:chararray, y:chararray, z:chararray), a:long,b:long}
I want to get output in below way:
(X:chararray, y:chararray, z:chararray , a:long,  b:long)
Solution : 
OUTPUT = FOREACH TEST GENERATE FLATTEN(group), a, b ;