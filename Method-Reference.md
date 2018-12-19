# Method References
Method references are a special form of the lambda expression. Since your lambda expressions are doing nothing other than invoking existing behavior (methods), you can achieve the same result by referring to it by name.

:: is used to refer to a method. <br/>
Method type arguments are inferred by JRE at runtime from the context it is defined.
 ## Types of Method References
   1. Static method reference
   2. Instance method reference of a particular object
   3. Instance method reference of an arbitrary object of a particular type
   4. Constructor reference

### 1. Static Method Reference
When you refer to the static method of Containing a class, e.g. **ClassName::someStaticMethodName**

```Java
class MethodReferenceExample {
  public static int compareByAge(Employee first, Employee second) {
    return Integer.compare(first.age, second.age);
  }
}
Comparator compareByAge = MethodReferenceExample::compareByAge;
```
### 2. Instance Method Reference of a Particular Object
When you refer to the instance method of the particular object, you will use the **containingObjectReference::someInstanceMethodName**
```Java
static class MyComparator {
  public int compareByFirstName(User first, User second) {
    return first.getFirstName().compareTo(second.getFirstName());
  }
  public int compareByLastName(User first, User second) {
    return first.getLastName().compareTo(second.getLastName());
}
private static void instanceMethodReference() {
  System.err.println("Instance method reference");
  List<User> users = Arrays.asList(new User("Gaurav", "Mazra"),
      new User("Arnav", "Singh"), new User("Daniel", "Verma"));
  MyComparator comparator = new MyComparator();
  System.out.println(users);
  Collections.sort(users, comparator::compareByFirstName);
  System.out.println(users);
}
```
### 3. Instance Method Reference of an Arbitrary Object 
When you refer to the instance method of a class with the ClassName , you will get the instance method reference of an arbitrary object of a particular type, such **asClassName::someInstanceMethod**;
```Java
Comparator<String> stringIgnoreCase = String::compareToIgnoreCase;
//this is equivalent to
Comparator<String> stringComparator = (first, second) -> first.compareToIgnoreCase(second);
```

### 4. Constructor Reference
When you refer to a constructor of a class in lambda, you will get a constructor reference, such as **ClassName::new**.
```Java
Function<String, Job> jobCreator = Job::new;
//the above function is equivalent to
Function<String, Job> jobCreator2 = (jobName) -> return new Job(jobName);
```

### 1.  Static Method Reference Examples:
```Java
import java.util.function.BiFunction;
public class MethodReferenceExample {	
  public static void sayHello(){
	System.out.println("Hello");
  }	
  public static int add(int a, int b){  
	return a+b;  
  }  	
  public static float add(int a, float b) {
	return a + b;
  }
  public static void main(String[] args) {		
	//both below are equal
	//SayHello hello= ()->sayHello();
	SayHello hello=MethodReferenceExample::sayHello;
	hello.say();
	
	//Using built in Functional interfaces
	BiFunction<Integer, Integer, Integer> biFunction= (a, b)-> add(a, b);
	//BiFunction<Integer, Integer, Integer> biFunction= MethodReferenceExample::add;
	int result= biFunction.apply(10, 20);
	System.out.println(result);
	
	//BiFunction<Integer, Float, Float> biFunctionFloat= (a, b)-> add(a, b);
	BiFunction<Integer, Float, Float> biFunctionFloat= MethodReferenceExample::add;
	float resultFloat= biFunctionFloat.apply(10, 20.5f);
	System.out.println(resultFloat);
}
}

interface SayHello{
   void say();
}
```
## 2. Reference to an Instance Method Examples:
```Java
import java.util.function.BiFunction;
public class MethodReferenceExample {	
public void sayHi(){
	System.out.println("Hi");
}	
public int Mul(int a, int b){  
	return a*b;  
}  	
public float Mul(int a, float b) {
	return a * b;
}
public static void main(String[] args) {		
//both below are equal
	//SayHello hello= ()->sayHello();
	SayHello hello=new MethodReferenceExample()::sayHi;
	hello.say();
	
	//Using built in Functional interfaces
	MethodReferenceExample refExample= new MethodReferenceExample();
	//BiFunction<Integer, Integer, Integer> biFunction= (a, b)-> refExample.Mul(a, b);
	BiFunction<Integer, Integer, Integer> biFunction= refExample::Mul;
	int result= biFunction.apply(10, 20);
	System.out.println(result);
	
	BiFunction<Integer, Float, Float> biFunctionFloat= (a, b)-> refExample.Mul(a, b);
	//BiFunction<Integer, Float, Float> biFunctionFloat= new MethodReferenceExample()::Mul;
	float resultFloat= biFunctionFloat.apply(10, 20.5f);
	System.out.println(resultFloat);
}
}

interface SayHello{
void say();
}
```
## 4. Reference to a Constructor Examples:
```java
interface Messageable{  
    Message getMessage(String msg);  
}  
class Message{  
    Message(String msg){  
        System.out.print(msg);  
    }  
}  
public class MethodReferenceExample {  
    public static void main(String[] args) {
        Messageable hello = Message::new;
        //Messageable hello = (msg) -> new Message(msg);
        hello.getMessage("Hello");  
    }  
}
```