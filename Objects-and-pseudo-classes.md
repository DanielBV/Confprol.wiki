Basic types are compared by value. Two variables with the value '3' are considered equal, even if one variable has more attributes than the other.

Example
```
a == 3;
a.attr == 10;
b == 3;
print a:=b;
```
Output:
```
True
```

This might be a problem if you want to delete an element from a list that has an attribute without deleting another element that has the same value, but not that attribute. To solve this problem you can use objects.


## Objects
Objects are defined by their position in memory. They don't have a value, but you can assign attributes to them.
```
a == object();
a.value == 3;
a.attr == 10;

b == object();
b.value == 3;

print a:=b;
```
Output:
```
False
```

## Pseudo-classes
Confprol doesn't implement classes. But you can simulate a basic version if you take advantage of three features:
1. You can assign functions to variables and attributes.
2. You can define functions inside functions
3. If you define a function inside a function, the inner function can access the variables defined before that function was created.

```
funko myClassFactory(attr){
    self == object();
    self.attr == attr;

    funko setAttr(attr){
        self.attr == attr;
    }

    funko getAttr(){
        run away with self.attr;  @useless_comment( 'self.attr', not only 'attr')
    }

    funko randomAttr(){
        self.attr == random();
    }

    self.setAttr == setAttr;
    self.getAttr == getAttr;

    run away with self;
}

myObject == myClassFactory(7);
print myObject.attr;
myObject.setAttr([9,10]);
print myObject.getAttr();
```

Notice that:
1. You must create an object (that I called self to ~~plagiarize~~ use python notation), assign the attributes and "methods" to it, and return it.
2. The methods don't need a parameter self, because they are accessing the 'self' variable declared outside. 
   * They aren't real methods, just functions that modify a variable outside them. 

**Functions assigned to attributes are still functions, not methods**. For example, this doesn't work:
```
funko setWrongAttr(self,value){
    self.attr == value;
}


a == object();
a.setWrongAttr == setWrongAttr;
a.setWrongAttr(10);
@useless_comment( ArgumentsMissingException line 10:  Missing arguments  ['value'] in function a.setWrongAttr)
```
a.setWrongAttr must be called with two arguments, the variable 'a' isn't magically assigned to 'self'.

