Welcome to the Java8 wiki!
## Functional Programming -Interfaces
```java
@FunctionalInterface
public interface MyFuncInterface {
	void doWork();
}
public class MainApp {
	public static void executeFunction(MyFuncInterface func) {
		func.doWork();
	}
	public static void main(String[] args) {
		executeFunction(new MyFuncInterface() {
			@Override
			public void doWork() {
				System.out.println("invoke Function using Anonymous Inner Class");
			}
		});
		// with Lambda Expression
		executeFunction(() -> System.out.println("invoke Function using Lambda Expression"));
	}
}
```
Without any extra methods and Direct Functional programming:
```java
@FunctionalInterface
public interface MyFuncInterface {
	void doWork();
}
public class MainApp {
public static void main(String[] args) {
  MyFuncInterface MI= () -> System.out.println("invoke Function using Lambda Expression");
  MI.doWork();
 }
}
```

### java.util.function Package
Java 8 provides the java.util.function package with a number of standard functional interfaces which are designed as a starter set for developers, these are some of them:
 - Predicate<T>: Represents a predicate (boolean-valued function) of one argument, functional method: **test(Object).**
 -  Consumer<T>: Represents an operation that accepts a single input argument and returns no result, functional method: **accept(Object)**.
 - Function<T,R>: Represents a function that accepts one argument and produces a result, functional method: **apply(Object).**
 - Supplier<T>: Provides an instance of a T (such as a factory), functional method: **get().**

This tutorial introduces 2 functional interfaces: Predicate and Function.

### 1. Predicate
Predicate interface has method test(Object) to return a boolean value. The idea for this functional interface is that an object is tested to be true or false.
```java
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);
}
```
#### Example:
```java
import java.util.Arrays;
import java.util.List;
import java.util.function.Predicate;
public class PridicateExamples {
	public static void main(String args[]) {
		List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9);

		System.out.println("Display all numbers > 5 in list");
		Predicate<Integer> greaterthan = i -> i > 5;
		checkList(list, greaterthan);

		System.out.println("\nDisplay all numbers < 5 in list");
		Predicate<Integer> lessthan = i -> i <= 5;
		checkList(list, lessthan);
	}
	private static void checkList(List<Integer> list, Predicate<Integer> predicate) {
		for (Integer value : list) {
			if (predicate.test(value)) {
				System.out.print(" " + value);
			}
		}
	}
}
```
### 2. Function
Function<T,R> interface takes a generic class T and returns a generic class R by the method apply(T t);
```java
@FunctionalInterface
public interface Function<T, R> {   
    R apply(T t);
}
```