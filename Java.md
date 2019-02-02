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

# Parallel Programming in Java

## 1. Task-Level Parallelism

### 1.1 Task Creation and Termination (Async, Finish)

```java
finish {
    async task1; // asynchronously exec task1
    task2; // exec task2 in parallel with task1
}
task3 // exec task3 after both task1 and task2 finished

// Note: async and finish are notations for algorithmic/pseudocode
```

### 1.2 Creating Tasks in Java's Fork/Join Framework

In order to use Fork/Join Framework in Java, a class extends `RecursiveAction` class, and specify `compute()` method.

FJ tasks are executed in a `ForkJoinPool`, which is a pool of java threads. This pool supports the `invokeAll()` method that combines both the `fork` and `join` operations by excuting a set of tasks in parallel, and waiting for their completion.

e.g. `invokeAll(left, right)` implicitly performs `fork()` operations on `left` and `right`, followed by `join()` operations on both objects.

```java
public class ASum extends RecursiveAction {
    static int threshold = 100;

    int[] array;
    int high,low;
    int sum;

    ASum(int[] array, int low, int high){
        this.array = array;
        this.low = low;
        this.high = high;
        this.sum = 0;
    }

    void computeDirectly() {
        for(int i = low; i < high; i++){
            sum += array[i];
        }
    }

    protected void compute() {
        if (array.length <= threshold) computeDirectly();
        else {
            invokeAll(
                new ASum(array, low, high/2),
                new ASum(array, high/2 + 1, high)
            );
        }
    }
}

public class Main {
    
    public static void main(String[] args) {

        int[] array = {1, 2, 3, 4, 5, 6};

        ForkJoinTask aSum = new ASum(array, 0, array.length);

        new ForkJoinPool().invoke(aSum);

        int result = ((ASum) aSum).sum;

        System.out.println("Result = " + result);

    }
}
```

### 1.3 Computation Graphs, Work, Span, Ideal Parallelism

**Computation Graph (CG)** model the execution of a parallel program as a partially ordered set

*WORK(G)*: The sum of the execution times of all nodes in CG G.
*SPAN(G)*: The length of longest path in G.

### 1.4 Multiprocessor schedulling, parallel speedup

Define Tp as the execution time of a CG on P processors, we observed that `Tinfinit <= Tp <= T1`
Define *Speedup(P)* = T1/Tp, and speedup must be less than then number of processor and also less than the ideal parallelism WORK/SPAN

### 1.5 Amdahi's Law

If q <= 1 is the fraction of WORK in a parallel program that must be excutred sequentially, then the best speedup that can be obtained for that program for any number of processors, P, is Speedup(P) <= 1/q

Amdahi's Law reminds us to watch out for sequenctial bottlenecks both when designing parallel algorithms and when implementing programs on real machines.

As an example, if q = 10%, then Amdahi's Law reminds us that the best possible speedup must be <= 10, regardless of the number of processors avaliable.

## 2. Functional Parallelism

### 2.1 Future Tasks

Future tasks are tasks with return values, and a future object is a 'handle' for accessing a task's return value.

Two key operation can be performed on a furture object.

* Assignment - `A` assigned a reference to a future object returned by a task of the form, `future {task-with-return-value}`. The content of the future object is constrained to be single assignment.
* Blocking read - The operation, `A.get()` waits until the task associated with future object `A` has completed, and then propagates the task's return value as the value return by `A.get()` 

*Futrures* and *Promises* originated in functional programming to decouple a value (a future) from how it was computed (a promise).

```java
public class SquareCalculator {    
     
    // pass in the instance of Future task and 
    // taking care of start task and give back valuable Future object
    private ExecutorService executor 
      = Executors.newSingleThreadExecutor();
     
    public Future<Integer> calculate(Integer input) {        
        return executor.submit(() -> {
            Thread.sleep(1000);
            return input * input;
        });
        // Implement call() method using lambda
    }
}
```
```java
Future<Integer> future = new SquareCalculator().calculate(10);
 
while(!future.isDone()) {
    System.out.println("Calculating...");
    Thread.sleep(300);
}
Integer result = future.get();
```
In Java, `ForkJoinTask` is an abstract calss which implements Future and is capable of running a large number of tasks hosted by a small number of actual threads in `ForkJoinPool`

`RecursiveTask` which returns a value upon completion, and `RecursiveAction` which dese not return anything, implement `ForkJoinTask`

```java
public class FactorialSquareCalculator extends RecursiveTask<Integer> {
  
    private Integer n;
 
    public FactorialSquareCalculator(Integer n) {
        this.n = n;
    }
 
    @Override
    protected Integer compute() {
        if (n <= 1) {
            return n;
        }
 
        FactorialSquareCalculator calculator 
          = new FactorialSquareCalculator(n - 1);
 
        // ForkJoinPool initiate the execution of this subtask async
        calculator.fork();
 
        return n * n + calculator.join();
    }
}
```
```java
// handle the execution and thread management
ForkJoinPool forkJoinPool = new ForkJoinPool();
 
FactorialSquareCalculator calculator = new FactorialSquareCalculator(10);
 
forkJoinPool.execute(calculator);
```

### 2.1.2 CompetableFuture
The `Future` interface is introduced in Java 5 to serve as a result of an async computation, but it did not have any methods to combine

In Java 8, the `CompletableFuture` was introduced with `CompletionStage`.
It is at the same time a building block and a framework with about 50 different methods for composing, combining, executing async computation steps and handle errors.

### 2.2 Creating Future Tasks in Java's Fork/Join Framework
1. A future task extends `RecursiveTask` instead of `ResursiveAction`
2. `compute()` in a future task must have a non-void return, whereas void is returned for `compute()` in `RecursiveAction`

```java
class Fibonacci extends RecursiveTask<Integer> {
   final int n;
   Fibonacci(int n) { this.n = n; }
   Integer compute() {
     if (n <= 1)
       return n;
     Fibonacci f1 = new Fibonacci(n - 1);
     f1.fork();
     Fibonacci f2 = new Fibonacci(n - 2);
     return f2.compute() + f1.join();
   }
 }
```
 
### 2.3 Memoization
 
**Memoization** is an optimaization technique used primarily to speed up conputer programs by storing the reuslts of expensive function calls and returning the cached result when the same inputs occur again.
 
The memoization pattern leads itself easily to paraleelization using futures by modifying the memoized data structure to store `{{x1, y1 = future(f(x1))}, {x2, y2 = future(f(x2))}}`. The lookup operation can then be replaced by a `get()` operation on the future value, if a future has already been created for the result of a given input. 

### 2.4 Java Stream
Java Stream provide a functional approach to operating on collections of data.

```java
students.stream()
    .filter(s -> s.getStatus() == Student.ACTIVE)
    .map(a -> a.getAge())
    .average();
```

An important benefit of using Java streams when possible is that the pipeline can be made to execute in parallel by designating the source to be a parallel stream by simply replacing `student.stream()` to `student.parallelStream()`, so that programmer does not worry about explicitly allocating intermediate collections, or about ensuring that parallel accesses to data collections are properly synchronized.

### 2.5 Determinism and Data Races

A parallel program is said to be **functionally deterministic** if it always computes the same result, when given the same input. And **stucturally deterministic** if it always computes the same conputation graph, when given the same input. A data races free program is not sufficient to guarantee determinism.

## 3 Loop Parallelism
### 3.1 Parallel Loops

Streams are a convenient notation for parallel loops with at most one output array

```java
finish {
for (p = head; p != null ; p = p.next) async compute(p);
}

// ==>

a = IntStream.rangeClosed(0, N-1).parallel().toArray(i -> b[i] + c[i]);
```