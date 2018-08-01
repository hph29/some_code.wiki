## Thread

* _Critical Section_: a code segment that accessed shared variables and has to be executed as an atomic action.
* _Mutual Exclusion_ a.k.a mutex: is a mechanism while a thread is accessing a shared variable, no other thread can access it by `mutex.lock()`
* _Semaphores_: similar to mutex, while having a counter to control how many resources may access resource simultaneously.
* **Semaphores and Mutual Exclusion are two mechanism to realize critical section**

## General

* `StringBuffer` thread safe, while `StringBuilder` is not
* `HashTable` thread safe not allow `null`, while `HashMap` is not and allow `null`
* How hash works: keys -> hash(key) -> find buckets -> entries (with linked listed)
* When implement equal it must implement hashcode, as equal is used to equality of hashcode of two objects.
* `LinkList` vs. `ArrayList`: LinkedList is faster in add and remove, but slower in get.
In brief, LinkedList should be preferred if: 
    * there are no large number of random access of element
    * there are a large number of add/remove operations
* `Hashmap`: array of reference, entry table 16 brackets, link-listed, load factor: 0.75, if greater, rehashing, double size.
* `Hashmap` contains an array of node and node can represent a class having following objects: `int hash`, `K key`, `V value`, `Node next`

## Design Patterns
* **Factory Pattern**: define an interface for creating an object, but let subclasses decide which class to instantiate.
e.g. `class NYPizzaStore extends PizzaStore`
* **Strategy Pattern**: defines a family of algorithms, encapsulates each one, and makes them interchangeable, strategy lets the algorithm vary independent from client and that use it.
e.g. 
    ```
    FlyWithWings extends FlyBehavior {...}
    FlyNoWay extends FlyBehavior {...}
    class Duck{FlyBehavior flyBehavor ...}
    ```
* **Observer Pattern**: defines a one-to-many dependency between objects so that when one object change state, all of its dependents are notified and updated automatically.
* **Decorator Pattern**: attaches additional responsibility to an object dynamically, provide a flexible alternative to subclassing for extending functionality.
