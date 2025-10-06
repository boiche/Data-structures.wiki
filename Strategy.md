Source: [DesignPatterns/Behavioral/Strategy](https://github.com/boiche/Data-structures/tree/master/DesignPatterns/Behavioral/Strategy)

The Strategy design pattern suggests that a behvaior of a code entity can be changed based on an condition. 

In the following example, a `SortingContext<T>` wraps all [sorting algorithms](https://github.com/boiche/Data-structures/tree/master/Algorithms/Sort) and is able to sort any `IList<T>` via the set algorithm. This algorithm can easily be swapped with another, without the need of refactoring `SortingContext<T>`. This pattern obeys the Single responsibility and Open/Closed principles of SOLID.