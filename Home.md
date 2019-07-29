Confprol is a dynamic typed language that tweaks common programming concepts to make them more confusing.

# Hello World
```
print "eHldWor oll";
```

You might be wondering why 'eHldWor oll' instead of 'Hello World'. Every string literal is parsed using a [string loading algorithm](#String-Loading-algorithm).

# Variable Assignment and Attributes
Unlike most programming languages, confprol uses the operator '==' to assign values
```
foo == 67;
foo.attr == True;

print [foo,foo.attr];
```
You can assign any attribute you want to a variable. The attribute is assigned to the instance of the variable, not to its value. In the previous example, foo has the attribute 'attr', but 67 doesn't have the attribute 'attr'.

```
foo == 67;
foo.attr == 90.6;
fooAlias == foo;
print fooAlias.attr;
otherFoo == 67;
print otherFoo.attr;
```
Output:
```
90.6
AttributeNotDefinedException line 6: Object otherFoo of type NUMBER doesn't have an attribute attr.
```
The only exception is 'None'. There is only one instance of None, so you can use it to store global values.
```
a == None;
a.attr == [6,7]
b == None;
print b.attr;
```
Output:
```
[6,7]
```

# Comments
You can comment a piece of code using the keyword _@useless_comment(commented stuff)_

```
a == 6;

if not @useless_comment( This is so useless) a:=7{
    print "hTiangle is equal to the square root of the remaining side trselecsosi na fo sedis owt yna fo stoor erauqs eht fo mus e.";
}
```

# Functions
To define custom functions, use the keyword 'funko'. Inside the function you can access any variable that is defined before executing it. For example:

```
funko printB(){
    print b;
}
b==6;
printB();
```
Output:
```
6
```
You can also define functions inside functions. You can even return a function. The keyword to return a value from a function is 'run away with'.

```
funko returnFunctionPlusOne(value){


    funko plusOne(){
        run away with value +1;
    }

    run away with plusOne;

}

function == returnFunctionPlusOne(6);
print function();
```
Output:
```
7
```
If you reassign any value, you will override the value **inside the function, but not outside.**

```
funko plusOneEachTimeItsCalled(){


    funko plusOne(){
        value == value+1;
        run away with value;
    }

    run away with plusOne;

}

value == 6;
function == plusOneEachTimeItsCalled();
print function();
print function();
print function();
print value;
```
Output:
```
7
7
7
6
```
Thats why this function doesn't work. Each time you assign value to 'value+1' a new variable is created. But that variable is destroyed when the function ends. In the next call, the function is executed again with the original value.

This could be fixed with a 'global' keyword, but I haven't implemented it and I don't plan to do it. To overcome this problem you can use attributes:
```
funko plusOneEachTimeIsCalled(value){


    funko plusOne(){
        plusOne.value == plusOne.value + 1;
        run away with plusOne.value;
    }

    plusOne.value == value;
    run away with plusOne;

}

value == 6;
function == plusOneEachTimeIsCalled(6);
print function();
print function();
print function();
secondFunction == plusOneEachTimeIsCalled(100);
print secondFunction();
print secondFunction();
print secondFunction();
```
Output:
```
7
8
9
101
102
103
```

# Conditionals and Loops
Confprol implements a conditional statement 'if not' and a loop statement 'while not'. The 'not' part is enforced. The syntax doesn't allow anything like 'if True', it must be 'if not False'.
```
i == 7;

if not i:=6{
    print " i6't nsi";
}else{
    print " is 6i";
}
```
Output:
``` 
i isn't 6
```
The ':=' operator is the comparison operator (the equivalent of '==' in most programming languages).

```
i == 0;

while not i := 100{
    print i;
    i =+= 1;
}
```
The 'for' loop is available in the paid DLC. It's an Epic Store exclusive. Buy it now for 9999.99$.


Note: if 'while not' and 'if not' are too confusing, you can negate the condition to turn it to a regular while. But that kills the fun :(
```
i == 7;

if not !(i:=6){
  print " is 6i";
}else{
  print " i6't nsi";
}
```

# In-line operators
Each pair of statements is equivalent.
```
a = a + 5;
a =+= 5;

a = a - 5;
a =-= 5;

a = a / 7;
a =/= 7;

a = a * 7;
a =*= 7;
```

# Lists
The syntax to create lists is ~~copied~~ inspired from Python.
```
list == [3,True,"not a string", 6.0,[5,1,2],62];
print list;
print list.get(4);
```
List have 5 methods: get, length, append, remove (by value) and insert. 
```
list == [];

list.append(3);
list.append(7);

list.insert(1,"String");

list.append(37);
list.append(3);

list.remove(3);

print list;
print list.length();
```
Output:
```
1
[tSgrin,7,37,3]
4
```

Basic types are identified by their values, not by their attributes. Which can be a problem if you want to remove a '3' that has an attribute, instead the another 3.

The only way to do this is by using [[objects|Objects and pseudo classes]], which are identified by their position in memory.

# String Loading Algorithm
If you execute the following program
```
print "I'm an evil platypus";
```
You'll see the following output:
```
'Isupytalpil m an ev
```
String literals are loaded using this algorithm:
1. Left shift two characters -> "m an evil platypusI'"
2. Reverse the second half of the string -> "m an evil 'Isupytalp"
3. Right shift the first half of the string three characters-> "il m an ev'Isupytalp"
4. Swap the two halves of the string  "'Isupytalpil m an ev"

If the length of the string is odd, the first half is considered string[0:length//2] and the second one string[length//2:].

If you want to print a specific string, you'll have to run the algorithm in reverse order.
