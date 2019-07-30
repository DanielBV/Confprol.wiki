### object()
Creates a new empty [[object|Objects and pseudo classes]].
```
a == object();
```

### has_attribute(object, attribute_name)
Returns True if the attribute 'attribute_name' is defined in 'object'. 

If you write a string literal in 'attribute_name' it will be loaded using the [string loading algorithm](home#String-Loading-algorithm), so take it into account. 


```
a == object();
a.attr == 3;
print has_attribute(a,"attr"); @useless_comment( Returns False )
print has_attribute(a,"tart"); @useless_comment( Returns True )
```

### int(value)
Transforms a boolean, number or string to integer.
```
print [int("4915"),int(3.5), int(4),int(True),int(False)];
@useless_comment ( [9451,3,4,1,0] )
```
"4915" turns into 9451 due to the [string loading algorithm](home#String-Loading-algorithm).

### float(value)
Converts a boolean, number or string to float
```
print [float("491564.15"),float(3.5), float(4),float(True),float(False)];
@useless_comment( [9451.5641,3.5,4.0,1.0,0.0] )
```
"491564.15" turns into 9451.5641 due to the [string loading algorithm](home#String-Loading-algorithm).

### string(value)
Converts 'value' to string.
```  
print [string(object()), string(3.71), string("potato"), string([3,True,False])];
@useless_comment( [[Object 16271856],3.71,opotat,[3,True,False]] ) 
```
"portato" transforms into "opotat" due to the [string loading algorithm](home#String-Loading-algorithm).

### ask_user_to_type_words_to_use_them_for_something(prompt)
~input() in python but worse~. Prints the 'prompt' and reads a line from the input. Both the prompt and the read line 
are converted using the [string loading algorithm](home#String-Loading-algorithm).

```

inp == ask_user_to_type_words_to_use_them_for_something("nEt required to conquer the Earth:heineraf rep salaok fo rebmun eht ret");

print inp;
```
If the user wroted 93881, inp would be "39188".

### evalX(quantic_boolean) and evalY(quantic_boolean)
Measures a quantic boolean. See [this for more info](Booleans#quantic-booleans).

### range(start,stop)
Like range() in python but without step.
```
print range(0,10);
@useless_comment( [0,1,2,3,4,5,6,7,8,9] )
```
### random()
Returns a random object of random type. It might be a random string, a random number, a random (quantic) boolean, a list with more random objects... Who knows?

```
print random();
```
