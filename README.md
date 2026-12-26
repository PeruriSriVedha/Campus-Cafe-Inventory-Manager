# Campus-Cafe-Inventory-Manager
## Warmup.java
I predicted the class would print

7 5.0 -126

Two

But line 15 surprised me. After the run, I observed that the case statements don't have break, which also caused line 15 to execute. So the actual output is

7 5.0 -126

Two

Three

## Static Variable and Instance Variable
An instance variable, name, belongs to the entities. So every time we add a product to stock, it has the name.

In contrast, a static variable, totalProducts, belongs to the class and isn't restricted to any single entity.

## Copy Constructor
The Copy Constructor will create a new product entity p2 by copying the field values of the original entity p1.
But changing p2.name doesn't affect p1.name. Cause they both have different memory locations.

## Narrow Type Casting
In Java, double variables will get more memory allocation than int variables. So changing a double to an int means we are narrowing the variable's memory allocation, which is not implicit in Java. So we need to explicitly cast the double variable with the (int) keyword while type casting. As we are narrowing the memory we will have some data loss. In this scenario, we lost the decimal portion. 
