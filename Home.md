#### Wrapper Classes:
It gives a Object appearance. Instead of Primitive.**Boolean, Byte, Double, Float, Integer, Long, Short**

#### Generics:
List<String>
#### Auto Boxing and Unboxing:
Automatic conversion that the java compiler makes between the primitive types and their 
corresponding object wrapper classes. 
Exmp: Converting an int to Integer. If the converion goes the other way, this is called Unboxing. 

Advantages of AutoBoxing:
No explicit typecasting is not required.
Auto Boxing helps in saving memory by reusing already created wrapper objects. 
Auto Boxing uses the static valueOf methods. 
````Java 
//2 Wrapper Objects which are created using new are not same objects. 
Integer nineA= new Integer(9);
Integer nineB= new Integer(9);
System.out.println(nineA== nineB); // false
System.out.println(nineA.equals(nineB)); // true

//2 Wrapper objects wcich are created using boxing are same objects. 
Integer nineA= 9; // Internally its converts to wrapperobject. 
Integer nineB= 9;
System.out.println(nineA== nineB); // true this is the advantages. it uses. 
System.out.println(nineA.equals(nineB)); // true
````
#### Strings:
<pre>
String is thread safe. 

If we are replacing a string number of times or in loops, its recomandation is try 
to use either StringBuilder or StringBuffer

Always try to use String litelas as below instead of new String. 

String s1= "Test"; //Strign literals. 
String s2= new String()

How String is thread safe though String methods are not synchronized. 
String is immutable ( once created can not be changed )object . 
The object created as a String is stored in the Constant String Pool. 
Every immutable object in Java is thread safe ,that implies String is also thread safe . 
String can not be used by two threads simultaneously.

StringBuffer:
StringBuffer is thread safe. 
Both String and StringBuffer are thread safe. 
All methods in String Buffer alss are implemented with synchronized keyword so all are thread safe. 

StringBuilder vs StringBuffer:
StringBuilder and StringBuffer both are not immutable. 
**StringBuilder is not thread safe. But StringBuffer is thread safe. **
StringBuilder performs better in situations where thread safe is not required. 
</pre>
#### Collections: List, Set Queue all these 3 extends from Collection.

#### List: Implements List
<pre>
maintains Insertion order.
Cares about which position each object is in. 
If element is added without specifying position- it is added at the end
// All most same time access for all operations- 
Insertion and Deletion are slower compared to LinkedList. 
// Its not thread safe.
</pre>
#### Vector:Implements List
<pre>
Its thread safe. All methods we will see with synchronized.

LinkedList: Implements List and Queue
Elements are doubly linked
Idela choice to implement stack or Queue
Iteration is slower than the Array list
Fast Insertion and Deletion
</pre>
#### Set and SortedSet:
<pre>
It doesn't allow duplicates.
SortedSet: Its a interface
Sorting.
Maintains sorted order
NavigableSet: Its a interface 
NavigableSet extends SortedSet
It will provides some extra navigation methods..Smaller than some element, bigger than some element.
</pre>

<pre>
</pre>
<pre>
</pre>