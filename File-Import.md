You can import files using the 'import' keyword. All the variables and functions in the imported file are added as attributes of an object. 

Main file:
```
print "xEthe importre ofeb detuce";
import ".\the_cake_is_a_pie.conf" as platypus;


print platypus.isEvil();
print platypus.number;
```

the_cake_is_a_pie.conf (in the same folder as the main file):
```


print "hTexecuteden eb sah si";


evil == True;

funko isEvil(){
    run away with evil;
}

number == 6;
```

Output:
```
Executed before the import
This has been executed
True
6
```

The path must be inside double quotes (the [string loading algorithm](home#String-Loading-algorithm) doesn't apply to imports). You can use an absolute path, or a path relative to the file being executed.

All the variables and functions in  ".\the_cake_is_a_pie.conf" become attributes of the object 'platypus' (you can change the name).