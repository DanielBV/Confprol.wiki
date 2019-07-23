Confprol is a dynamic typed language that tweaks common programming concepts to make them more confusing.

# Hello World
```
print "eHldWor oll";
```

You might be wondering why 'eHldWor oll' instead of 'Hello World'. Every string literal is parsed using a [string loading algorithm](#String-Loading-algorithm).


# String Loading algorithm
If you execute the following program
```
print "I'm an evil platypus";
```
You'll see the following output:
```
'Isupytalpil m an ev
```
Strings literals are loaded using this algorithm:
1. Left shift two characters -> "m an evil platypusI'"
2. Reverse the second half of the string -> "m an evil 'Isupytalp"
3. Right shift the first half of the string three characters-> "il m an ev'Isupytalp"
4. Swap the two halves of the string  "'Isupytalpil m an ev"

If you want to print a specific string, you'll have to run the algorithm in reverse order.
If the length of the string is odd, the first half is considered string[0:length//2] and the second one string[length//2:].