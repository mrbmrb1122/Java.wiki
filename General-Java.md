General Java

#### 1) ArrayList, LinkedList, and Vector are all implementations of the List interface. Which of them is most efficient for adding and removing elements from the list?
Of the three, LinkedList is generally going to give you the best performance. Here’s why: <br/>
ArrayList and Vector each use an array to store the elements of the list. As a result, when an element is inserted into (or removed from) the middle of the list, the elements that follow must all be shifted accordingly. Vector is synchronized, so if a thread-safe implementation is not needed, it is recommended to use ArrayList rather than Vector.
<p>
LinkedList, on the other hand, is implemented using a doubly linked list. As a result, an inserting or removing an element only requires updating the links that immediately precede and follow the element being inserted or removed.
</p>

#### 2) Set, HashSet and TreeSet, how do you choose between these:
At first glance, **HashSet** is superior in almost every way: O(1) add, remove and contains, vs. O(log(N)) for TreeSet.

However, **TreeSet** is indispensable when you wish to maintain order over the inserted elements or query for a range of elements within the set.

#### 3) Sleep and wait() methods
**sleep()** is a blocking operation that keeps a hold on the monitor / lock of the shared object for the specified number of milliseconds.

**wait()** on the other hand, simply pauses the thread until either (a) the specified number of milliseconds have elapsed or (b) it receives a desired notification from another thread (whichever is first), without keeping a hold on the monitor/lock of the shared object.

**sleep()** is most commonly used for polling, or to check for certain results, at a regular interval. **wait()** is generally used in multithreaded applications, in conjunction with notify() / notifyAll(), to achieve synchronization and avoid race conditions.

#### 4) Reflection in Java:
Reflection allows programmatic access to information about a Java program’s types. 
[Example](https://www.geeksforgeeks.org/reflection-in-java/)
```java
import java.lang.reflect.Method; 
import java.lang.reflect.Field; 
import java.lang.reflect.Constructor; 
public static void main(String args[]) throws Exception 
{ 
 Test obj = new Test();
 Class cls = obj.getClass(); 
 System.out.println("The name of class is " + cls.getName());
 
 Constructor constructor = cls.getConstructor(); 
 System.out.println("The name of constructor is " + constructor.getName()); 
 
 Method[] methods = cls.getMethods();
  for (Method method:methods) 
    System.out.println(method.getName());
```

#### 4) Strings:
In general, String s = "Test" is more efficient to use than String s = new String("Test").

In the case of String s = "Test", a String with the value “Test” will be created in the String pool. If another String with the same value is then created (e.g., String s2 = "Test"), it will reference this same object in the String pool.

However, if you use String s = new String("Test"), in addition to creating a String with the value “Test” in the String pool, that String object will then be passed to the constructor of the String Object (i.e., new String("Test")) and will create another String object (not in the String pool) with that value. Each such call will therefore create an additional String object (e.g., String s2 = new String("Test") would create an addition String object, rather than just reusing the same String object from the String pool).

