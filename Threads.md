#### Threads Creation:
 - Extending Thread Class
 - Implementing Runnable Interface
 - By using Callable Interface (Executer Services)

#### Extending Thread:
```java
Class MyThread extends Thread{
public void run(){
...
}
}

//Running the thread by using extends Thread:
MyThread myThread = new MyThread ();
myThread.start();

```
#### RUnnable Interface:
```java
Class MyThreadRunnable implements Runnable{

public void run(){
...
}
}

//Running the thread by using implements RUnnable:
MyThreadRunnable myRunnableThread = new MyThreadRunnable();
Thread myThread= new Thread(myRunnableThread);
myThread.start();
```
#### Different States:

- New 
- RUNNABLE : I dont have CPU, but i'm ready.
- RUNNING : I have CPU and running on it
- BLocked/WAITING : I'm waiting for something - I/O or another thread.
- TERMINATED/DEAD

#### ExecutorServices:
The Java.util.concurrent.ExecutorService interface is a new way of executing tasks asynchronously in the background. ES is very similar to thread pool. 

Exmaple for ES:
Below is the example how to create an executor service and use it to run task implementing Runnable Interface. 
````java
//If we want to create single thread.
ExecutorService executorService= Executors.newSingleThreadExecutor();
executorService.execute(new Runnable()){
  public void run(){
    system.out.println("From Executor Service");
  }
});
````
#### Different ways of creating threads by suing ES:
<pre>
1) Single thread :
  ExecutorService executorService= Executors.newSingleThreadExecutor();
2) Fixed number of Threads and Pool:
  ExecutorService executorService= Executors.newFixedThreadPool(10);
3) Scheduling and delay:
  ExecutorService executorService= Executors.newScheduledThreadPool(10);
</pre>

#### How do you check wheather an Executable Service task executed successfully?
We can use Future to check the return value. Futur method returns null, if the task is successfully finished.
````java
Future feture= executorService.execute(new Runnable()){
  public void run(){
    system.out.println("From Executor Service");
  }
});
future.get(); // returns null if the task has finished correctly.
````
#### What's Callable? how do you execute a Callable from ES ?
If we implement ES by Runnable interface, in the run method there is no return type(its void). So we won't get anything back. However, a Callable inteface's call method has a return type. If you have multiple return values possible from task. Also check the task is completed or not. 
````java
Future feture= executorService.submit(new Callable()){ // callable instead of Runnable
  public String call(){   // call method with return String instead of run method with void return type.
     return "TEST RESULT";
  }
});

feture.get(); // get the return type of above call method. 
````
#### What is synchronization of Threads?

