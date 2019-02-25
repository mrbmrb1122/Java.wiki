- List: 
    - **ArrayList:**
    - **LinkedList:**
       ````java
            public class LinkedList<E> extends AbstractSequentialList<E> implements List<E>, Deque<E>, Cloneable, 
            java.io.Serializable
        ````
    - **Vector:** Its Synchronized class
      ````java
           public class Vector<E> extends AbstractList<E> implements List<E>, RandomAccess, Cloneable, 
           java.io.Serializable

      ````
    - **Stack:** class represents a last-in-first-out * (LIFO) stack of objects.
        ````java
          class Stack<E> extends Vector<E>
        ````
    - **CopyOnWriteArrayList:** A thread-safe variant of ArrayList. java.util.concurrent;
        ````java
         public class CopyOnWriteArrayList<E> implements List<E>, RandomAccess, Cloneable, java.io.Serializable
        ````
- Queue: 
    Order elements in a * FIFO (first-in-first-out) manner. 

    Methods:
         ```` java
            E poll();  //Retrieves and removes the head of this queue
            E peek();  //Retrieves, but does not remove, the head of this queue
        ````
   -  **Deque** :    Interface
        ````java
           public interface Deque<E> extends Queue<E> {
            E getFirst();
            E pollFirst();
            E pollLast();
            addFirst(E e);
            addLast(E e);
            push(E e);
            E pop();
          }
        ````
 - Set: 
   - **HashSet:** 
        ````java
         public class HashSet<E> extends AbstractSet<E> implements Set<E>, Cloneable, java.io.Serializable
       ````
   - **LinkedHashSet:** Maintains Insertion order.
      ````java
        public class LinkedHashSet<E> extends HashSet<E> implements Set<E>, Cloneable, java.io.Serializable
      ````
   - **TreeSet:**
      ````java
         public class TreeSet<E> extends AbstractSet<E> implements NavigableSet<E>, Cloneable, java.io.Serializable {}

         public interface NavigableSet<E> extends SortedSet<E> {}
      ````
   - **SynchronizedSet:** 
      ````java
       static class SynchronizedSet<E> extends SynchronizedCollection<E> implements Set<E>
      ````

- Map:

  - HashMap:
       ````java
         public class HashMap<K,V> extends AbstractMap<K,V> implements Map<K,V>, Cloneable, Serializable { }
       ````
  - LinkedHashMap:
       ````java
        public class LinkedHashMap<K,V> extends HashMap<K,V> implements Map<K,V>
       ````
  - HashTable:
       ````java
       public class Hashtable<K,V> extends Dictionary<K,V> implements Map<K,V>, Cloneable, java.io.Serializable
       ````
  - TreeMap:
       ````java
        public class TreeSet<E> extends AbstractSet<E> implements NavigableSet<E>, Cloneable, java.io.Serializable{}
 
        public interface NavigableSet<E> extends SortedSet<E> { }
       ````
