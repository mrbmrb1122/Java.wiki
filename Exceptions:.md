### Exceptions:
#### Checked Exceptions:
- The classes that extend Throwable/Exception class except RuntimeException and Error are known as checked exceptions. 
- For CheckedExceptions we have to catch exceptions by using either Throws or Try/Catch. other wise it will give you compilation error. See below example.
- Checked exceptions are checked at compile-time.
- Example: **IOException, SQLException etc, InterruptedException, ParseException, CloneNotSupportedException.**


#### UnChecked Exceptions:
- The classes that extend RuntimeException are known as unchecked exceptions. 
- Unchekced Exceptions are no need to handle/catch by using either try/catch or Throws. See below example.
- Unchecked exceptions are not checked at compile-time.
- Example: **ArithmeticException, NullPointerException etc, ArrayIndexOutOfBoundsException, ClassCastException, ConcurrentModificationException, IllegalArgumentException**

#### Why RunTIme Exception is not a CheckedException even though its extended from Exception.
Yeay.. Unchecked Exceptions — The Controversy. 
I feel like it is because while implementing unchecked classes, Java uses the throws keyword implicitely.
Its more kind of JVm than the JDk. 

#### Why and when to use Checked  and Unchecked Exception:
Here's the bottom line guideline: If a client can reasonably be expected to recover from an exception, make it a checked exception. If a client cannot do anything to recover from the exception, make it an unchecked exception.

Use checked exceptions where you know how to handle the exception, that is, when you can write a catch block that actually does something. 

Use unchecked exceptions for all the problems you don't know what to do with, and let them propagate out to the point where you can do something with them, even if it's just to log something like "the program failed/can't handle this HTTP request because..."

#### Try with Resources: Java 7
````Java
try(BufferReader br= new BufferReader(new FileReader("FilPath"))){
}
````
Java automatically clears/close the br object with Try resource instead of specifing in Finally. 

#### How Try with Resources will work?
By using AutoClosable interface.
Public interface AutoCloseable(){
void close throws Excetpion()
}

#### Exception Handling best practices:
- Never Hide exceptions
- Do not use excetpion handling for flow control in a program. Performance impact. 
- Think about the user. What does the usee want to see if there is an exception. 
- Have global Exception handling and Hirarichy the exceptions. 


Example:
````Java
package com.exception;

public class ExceptionExample {
	
	public static void main(String[] args) {
		ExceptionExample example = new ExceptionExample();
		example.throwUnCheckedException("UnChecked");
		try {
			example.throwCheckedException("UnChecked");
		} catch (CheckedExceptionExmp e) {
			e.printStackTrace();
		}
	}
	
	private void throwCheckedException(String input) throws CheckedExceptionExmp {	// In this method we have to implement either Throws or Try/Catch. other wise it will give you compilation error.  	
			throw new CheckedExceptionExmp();		
	}
	//For unchekced Exceptions  no need to implement either try/catch or Throws. 
	private void throwUnCheckedException(String input) {
		throw new UnCheckedExceptionExmp();
	}
}

class CheckedExceptionExmp extends Exception{
	public CheckedExceptionExmp() {
		super();
	}
	public CheckedExceptionExmp(String message, Throwable cause, boolean enableSuppression,
			boolean writableStackTrace) {
		super(message, cause, enableSuppression, writableStackTrace);
	}
	public CheckedExceptionExmp(String message, Throwable cause) {
		super(message, cause);
		
	}
	public CheckedExceptionExmp(String message) {
		super(message);
	}
	public CheckedExceptionExmp(Throwable cause) {
		super(cause);
	}
}

class UnCheckedExceptionExmp extends RuntimeException{
	public UnCheckedExceptionExmp() {
		super();
	}
	public UnCheckedExceptionExmp(String message, Throwable cause, boolean enableSuppression,
			boolean writableStackTrace) {
		super(message, cause, enableSuppression, writableStackTrace);
	}
	public UnCheckedExceptionExmp(String message, Throwable cause) {
		super(message, cause);
	}
	public UnCheckedExceptionExmp(String message) {
		super(message);
	}
	public UnCheckedExceptionExmp(Throwable cause) {
		super(cause);
	}
}

````