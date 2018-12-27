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
