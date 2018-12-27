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

#### 5) Does overriding the hashCode() method have any performance implication?
Poor hash code function will result in the frequent collision in HashMap which eventually increases the time for adding an object into Hash Map.

From Java 8 onwards though, collision will not impact performance as much as it does in earlier versions, because after a threshold the linked list will be replaced by the binary tree, which will give you O(logN) performance in the worst case, as compared to O(n) of linked list.

#### 6) What is a Singleton? 
Singleton in Java is a class with just one instance in the whole Java application, for example, **java.lang.Runtime** is a Singleton class.

#### 7) What will be the problem if you don’t override hashCode() method ?
If you don’t override the equals method, then the contract between equals and hashcode will not work, according to which, two objects which are equal by equals() must have the same hashcode. In this case, an other object may return different hashCode and will be stored on that location, which breaks invariant of HashMap class, because they are not supposed to allow duplicate keys.

When you add object using put() method, it iterate through all Map.Entry object present in that bucket location, and update value of previous mapping, if Map already contains that key. This will not work if hashcode is not overridden.

#### 8) Which two methods you need to implement to use an Object as key in HashMap?
In order to use any object as Key in HashMap or Hashtable, it must implement equals and hash-code methods in Java. Read How HashMap works in Java for a detailed explanation on how equals and hash code method is used to put and get an object from HashMap.

#### 9) What is heap and stack in a process?

They are two separate areas of memory in the same process. Talking about Java, the stack is used to store primitive values and reference type to object but actual object is always created in heap. One critical difference between heap and stack is that heap memory is shared by all threads but each thread has their own stack.

#### 10) What is the difference between DOM and SAX parser?
DOM parser is an in-memory parser so it loads whole XML file in memory and create a DOM tree to parse. SAX parser is an event based parser, so it parses XML document based on the event received e.g. opening tag, closing tag, the start of attribute or end of the attribute. Because of their working methodology, DOM parser is not suitable for large XML file as they will take a lot of space in memory and your process may run out of memory, SAX is the one which should be used to parse large files. For small files, DOM is usually much faster than SAX.

#### 11) What is Immutable class mean?
A class is said to be Immutable if its state cannot be changed once created, for example, String in Java is immutable,
Integer, and other wrapper classes. 

#### 12) What is SQL injection?
In Java, you can avoid SQL injection by using Prepared statement.
#### 13) What is a couple of ways to resolve collision in the hash table? 
linear probing, double hashing, and chaining. In linear probing, if the bucket is already occupied then function check next bucket linearly until it finds an empty one, while in chaining, multiple elements are stored in same bucket location.
