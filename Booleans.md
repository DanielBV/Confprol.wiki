Most programming languages have two boolean values: 'True' and 'False'. That's really boring. **Confprol implements more booleans to make your program more unpredictable and fun.**

### Basic Booleans
Booooooooooooooooooooooooooring
```
a == True;
b == False;
``` 

### Quantic booleans
Confrol implements booleans in two quantic axis: X and Y. This booleans must be evaluated on a axis, using the functions _evalX_ and _evalY_. 

```
bool == xTrue;
print evalX(bool) := True; @useless_comment( Always True)
```
Evaluating a quantic boolean on the wrong axis returns either True or False (50-50 chance) and changes the axis of the boolean.
```
bool == yFalse;

print evalX(bool) := True; @useless_comment( 50% True, 50% False)

print evalX(bool) := evalX(bool);
@useless_comment ( Always returns True, because in the first evalX the axis of boolean changed to X)
```

There isn't a way to determine the axis or value of a quantic boolean without measuring it (which might destroy the original value and the original axis). You can't make a copy either (No-cloning theorem).

### Other booleans 
#### TrueExceptFridays
```
a == TrueExceptFridays;
print a := True;
```
Prints True if the date of the computer isn't set to a Friday. 

There isn't a boolean for every day of the week, just for Fridays. Who would want a boolean that is True except Sundays? That's ridiculous.

#### MillionToOneChance
```
a == MillionToOneChance;
print a := True;
```
Has a million to one chance of being True.