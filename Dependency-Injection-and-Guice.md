In Java, an object oriented language - objects mirror the real world entities, have fields (state) and methods (behavior).
In a standard object oriented program, to construct any particular object you have to first know how to construct all of its fields -- you must first know how to construct an object's initial state, in order to be able to construct the object itself.
For small programs like the following, constructing the object where you work on all the pieces, that's not terrible.
```java
public class Book {
    private final String title;
    private final String author;
    
    public Book (String title, String author) {
        this.title = title;
        this.author = author; 
    }
    
    public static void main(String[] args) {
        Book book1 = new Book("The Name of the Wind", "Patrick Rothfuss");
        Book book2 = new Book("The Eye of the World", "Robert Jordon");
    }
}
```
But imagine that `Book` depended on a great many complex fields, each of which had its own set of dependencies. You can imagine that it would quickly become extremely tedious to do anything, because you would first have to understand exactly how everything depends on everything else.

You can characterize a program as a tree of dependencies (starting with the top level dependencies, and ending with the leaf nodes which are simple to construct, like Book object above)

### Example of a partial dependency graph for a car
![image](https://user-images.githubusercontent.com/4119492/154812539-1fdb05cc-7d90-4595-a56a-e65a64a91e4b.png)

Based on this view of a car, you can't build one correctly until you can build a wheel (which requires a rim, rubber). Solution to this problem is DEPENDENCY INJECTION.

### DEPENDENCY INJECTION
When using dependency injection, you would simply indicate that you need wheels, antenna and an engine to build a car. 
`Guice` is Google's Java dependency injection framework which uses Java annotations.
1. `@Inject`: this class is going to be built by Guice, and all of its dependencies should be injected (which means all of their dependencies must be known by Guice)
2. `@Named`: this is a particular instance of a class -- Guice is either being made aware of a named instance, or being instructed to provide a named instance
3. `@Provides`: the return value of the method annotated is added to Guice's known dependency graph

``` java
public class Car {
    private final List<Wheel> wheels;
    private final Antenna antenna;
    private final Engine engine;
    
    @Inject
    public Car (List<Wheel> wheels,
                Antenna antenna,
                Engine engine) {
      this.wheels = wheels;
      this.antenna = antenna;
      this.engine = engine;
    }
}
```

WHY DEPENDENCY INJECTION?
https://www.journaldev.com/2394/java-dependency-injection-design-pattern-example-tutorial


Google Guice
https://www.journaldev.com/2403/google-guice-dependency-injection-example-tutorial