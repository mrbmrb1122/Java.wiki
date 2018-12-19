## Java Streams Examples
```java
import java.io.IOException;
import java.io.PrintWriter;
import java.net.URI;
import java.net.URISyntaxException;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collection;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeSet;
import java.util.Vector;
import java.util.function.Consumer;
import java.util.function.Predicate;
import java.util.function.Supplier;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class StearmsAndForEach {

	public static void main(String[] args) {

		List<Student> students = new ArrayList<Student>(Arrays.asList(new Student("Madhu", "Reddy", 30),
				new Student("Ravi", "Caroll", 42), new Student("Chandra", "Carly", 50),
				new Student("Sirisha", "Reddy", 32), new Student("Raju", "Reddy", 40)));

		// Java 8 with more clear
		Comparator<Student> comparator = (s1, s2) -> s1.getFname().compareTo(s2.getFname());
		Collections.sort(students, comparator);
		
		Consumer<Student> consumnerFunction = student -> System.out.println(student.getFname() + " " + student.getLname());
		students.forEach(consumnerFunction);
		
		System.out.println("Print Names which are first names starts with R");
		
		Predicate<Student> studentPredicate = student -> student.getFname().startsWith("R");
		for(Student student:students){
			if(studentPredicate.test(student)){
				System.out.println(student.getFname());
			}
		}		

		//Streams Examples 
		System.out.println("Streams Examples");
		students.stream().filter(student -> student.getFname().startsWith("R")).forEach(student -> System.out.println(student));
		
		students.stream().sorted((s1, s2) -> s1.getFname().compareTo(s2.getFname())).forEach(student ->System.out.println(student));
		
		boolean isMexists= students.stream().allMatch(student -> student.getFname().contains("a"));
		System.out.println("Is M exists in First name = "+ isMexists);
		
		//Both are same 
		Stream.of("one", "two", "three", "four").filter(e -> e.length() > 3).map(e-> e.toUpperCase()).sorted().forEach( s -> System.out.println(s));
        Stream.of("one", "two", "three", "four").filter(e -> e.length() > 3).map(String::toUpperCase).sorted().forEach(System.out::println);
		
        Arrays.stream(new String[]{"Madhu", "Bhavanam"}).sorted().forEach(System.out::println); // OP= Bhavanam Madhu
		
        Arrays.stream(new int[] {1, 2, 3}).map(n -> 2 * n + 1).average().ifPresent(System.out::println); //OP= 5.0
        
        // Collect: Collect 
        System.out.println("Collect and print all student who is age greater than 40");
        List<Student> allStudentsAbove40= students.stream().filter(student -> student.getAge()>40).collect(Collectors.toList());
        allStudentsAbove40.forEach(student-> System.out.println(student));
        
        // findFirst: finds and returns the first entry. or else return null.
        System.out.println("finds and returns the first entry who is age greater than 40");
        Student studentabove40= students.stream().filter(student -> student.getAge()>40).findFirst().orElse(null);
        System.out.println(studentabove40);
        
        //toArray: If we need to get an array out of the stream
        System.out.println("Stream to Array");        
        Student[] studentArray = students.stream().toArray(Student[]::new);
        
        //FlatMap: flatten the data structure to simplify further operations
		List<List<String>> namesNested = Arrays.asList(Arrays.asList("Jeff", "Bezos"), Arrays.asList("Bill", "Gates"),Arrays.asList("Mark", "Zuck"));
		List<String> namesFlatStream = namesNested.stream().flatMap(Collection::stream).collect(Collectors.toList());

        
        //peek:forEach() is terminal operation, if we do foreach, we can't do any other operations after that. 
		//sometimes we need to perform multiple operations on each element. That time we can use peek
		students.stream().filter( student-> student.getAge()>30).forEach(e-> System.out.println(e)); //after this we can't be able to do any stream operations.
		//so to overcome this problem, we will use peek
		System.out.println("Peek example");
		students.stream().filter( student-> student.getAge()>30).peek(e-> System.out.println(e)).filter(e->e.getFname().startsWith("S")).forEach(s->System.out.println(s));
		
		
		//sorted : with comparator
		List<Student> studentsList = students.stream().sorted((e1, e2) -> e1.getFname().compareTo(e2.getFname()))
				.collect(Collectors.toList());
		
		//Limit and skip: short-circuiting operations. skip() to skip first 2 elements, limit() to limit to 2
		System.out.println("short-circuiting operations example");
		List<Student> skipfirst2andLimitTO2= students.stream().skip(2).limit(2).collect(Collectors.toList());
		skipfirst2andLimitTO2.forEach(st -> System.out.println(st));
		
		//min and max: return the minimum and maximum element in the stream respectively
		System.out.println("Stream Min example ");
		Student lessAgeStudent = students.stream().min((s1, s2) -> s1.getAge() - s2.getAge()).orElse(null);
		System.out.println(lessAgeStudent);

		//Max: finding max age with max , Comparator.comparing()
		System.out.println("finding max age with max , Comparator.comparing()");
		Student maxAgeStudent = students.stream().max(Comparator.comparing( student -> student.getAge())).orElse(null);
		System.out.println(maxAgeStudent);
		
		//reduce: performs a reduction on the elements of the stream
		//Syntax: reduce(BinaryOperator accumulator)
		int[] array = {23,43,56,97,32};
		Arrays.stream(array).reduce((x,y) -> x+y).ifPresent(s -> System.out.println(s)); //OP= 251
		//Syntax 2: reduce(T identity, BinaryOperator<T> accumulator)    // Identity and Accumulator
		int sum = Arrays.stream(array).reduce(100, (x,y) -> x+y);
		System.out.println(sum);  // OP= 351
		
		//Advanced collect : Joining
		System.out.println("Advanced collect : Joining example");
		String allStudentNames= students.stream().map(s -> s.getFname()).collect(Collectors.joining(",")).toString();
		System.out.println(allStudentNames); //OP= Chandra,Madhu,Raju,Ravi,Sirisha
		
		//Advanced collect : toCollection
		System.out.println("Advanced collect : toCollection");
		TreeSet<String> stdNamesSet= students.stream().map(s -> s.getFname()).collect(Collectors.toCollection(TreeSet::new));
		stdNamesSet.forEach(s -> System.out.println(s)); //OP= Chandra,Madhu,Raju,Ravi,Sirisha
		
		Vector<String> stdNamesVector= students.stream().map(s -> s.getFname()).collect(Collectors.toCollection(Vector::new));
		stdNamesVector.forEach(s -> System.out.println(s)); //OP= Chandra,Madhu,Raju,Ravi,Sirisha
		
		//Advanced collect : partitioningBy
		//partitioningBy: We can partition a stream into two (Since its accept predicate- true or false) – based on whether the elements satisfy certain criteria or not.
		System.out.println("Advanced collect : partitioningBy");
		List<Integer> numbers = Arrays.asList(2, 4, 5, 6, 8);
	    Map<Boolean, List<Integer>> isEven = numbers.stream().collect(Collectors.partitioningBy(i -> i % 2 == 0));
	    isEven.forEach((key, value)-> System.out.println("Key ="+ key + " values"+ value)); //OP= Key =false values[5]  \n Key =true values[2, 4, 6, 8]
	    
	    //Advanced collect :groupingBy
	    //groupingBy() offers advanced partitioning(accepts Function- it returns anything) – where we can partition the stream into more than just two groups.
	    System.out.println("Advanced collect :groupingBy");
	    Map<String, List<Student>> groupBy = students.stream().collect(Collectors.groupingBy(s -> s.getLname()));
	    groupBy.forEach((key, value)-> System.out.println("Key ="+ key + " values"+ value));
		/*OP=
		Key =Reddy values[FName=Madhu, LName=Reddy, age=30, FName=Raju, LName=Reddy, age=40, FName=Sirisha, LName=Reddy, age=32]
		Key =Caroll values[FName=Ravi, LName=Caroll, age=42]
		Key =Carly values[FName=Chandra, LName=Carly, age=50]*/
	    
     	//Advanced collect :mapping
	    //
	    System.out.println("Advanced collect :mapping");
	    List<String> stdAllNames = students.stream().collect(Collectors.mapping(Student::getFname, Collectors.toList()));
	    stdAllNames.forEach(System.out::println);
	    Map<String, List<Integer>> lastNameGroupBy = students.stream().collect(Collectors.groupingBy(s -> s.getLname(), Collectors.mapping(Student::getAge, Collectors.toList())));
	    groupBy.forEach((key, value)-> System.out.println("Key ="+ key + " values"+ value));
	    
	    //Parallel Streams
	    System.out.println("Parallel Streams");
	    students.stream().parallel().forEach(s->System.out.println(s));
	    //OP=1st time Run
	    /*FName=Raju, LName=Reddy, age=40
        FName=Ravi, LName=Caroll, age=42
	    FName=Chandra, LName=Carly, age=50
	    FName=Sirisha, LName=Reddy, age=32
	    FName=Madhu, LName=Reddy, age=30*/
	    //2nd time run
	    /*FName=Raju, LName=Reddy, age=40
	    FName=Chandra, LName=Carly, age=50
	    FName=Sirisha, LName=Reddy, age=32
	    FName=Ravi, LName=Caroll, age=42
	    FName=Madhu, LName=Reddy, age=30*/	    
	    
		
	    
		List<Integer> intList = Arrays.asList(2, 4, 5, 6, 8);
		boolean allEven = intList.stream().allMatch(i -> 
		{
			System.out.println("All Match testing ="+ i);
			if(i % 2 == 0)
			 return true;
			 else return false;
		});    // OP allEven= flase , it prints 2, 4, 5.
		
		boolean oneEven = intList.stream().anyMatch(i -> i % 2 == 0); // OP= true
		boolean noneMultipleOfThree = intList.stream().noneMatch(i -> i % 3 == 0); //OP = false
		
		
		Stream.of("d2", "a2", "b1").filter(s -> {
            System.out.println("filter: " + s);
            return true;
        }).forEach(s -> System.out.println("forEach: " + s)); //OP: filter: d2, forEach: d2,filter: a2, forEach: a2, filter: b1, forEach: b1 
        
        
		Stream.of("d2", "a2", "b1", "b3", "c").filter(s -> {
			System.out.println("filter: " + s);
			return false;
		}).forEach(s -> System.out.println("forEach: " + s)); // OP: filter: d2
																// , filter: a2,
																// filter: b1

		// Java 8 streams cannot be reused. As soon as you call any terminal
		// operation the stream is closed:
		Stream<String> stream = Stream.of("d2", "a2", "b1").filter(s -> s.startsWith("a"));

		stream.anyMatch(s -> true); // ok , since it's first operation on steam. We can do only one operation.
		//stream.noneMatch(s -> true); // exception, java.lang.IllegalStateException: stream has already been operated upon or closed
		
		//TO overcome the above problem. We have to use stream supplier
		Supplier<Stream<String>> streamSupplier = () -> Stream.of("d2", "a2", "b1").filter(s -> s.startsWith("a"));

		streamSupplier.get().anyMatch(s -> true); // ok
		streamSupplier.get().noneMatch(s -> true); // ok	
		
		//Maps. 
		Map<Integer, List<Student>> studentsMap=students.stream().collect(Collectors.groupingBy(p -> p.age));
		studentsMap.forEach((age, p) -> System.out.println("Age ="+age +" "+ "Student List =" + p));
		
		Map<Integer, Student> allStudentsMap=new HashMap<>();
		allStudentsMap.put(1, new Student("Ram", "Aare", 30));
		allStudentsMap.put(2, new Student("Venkat", "Ch", 20));
		allStudentsMap.put(3, new Student("Anji", "Th", 50));
		allStudentsMap.put(4, new Student("Madhu", "Bh", 15));
		//in Maps there is no stream. Because stream method is available in Collection interface. Map doesn't implementes Collection interface
		
		//File Operations Streams:
		String[] words = { "hello", "refer", "world", "level" };
		
		//Writing Data into Files
		String fileName="C://src//J8//J8Examples//src//Test.txt";
		try (PrintWriter pw = new PrintWriter(Files.newBufferedWriter(Paths.get(fileName)))) {
			Stream.of(words).forEach(pw::println);
		} catch (IOException e3) {
			// TODO Auto-generated catch block			
			e3.printStackTrace();
		}
		
		//Reading data from Files
		try{
			Stream<String> strStream=Files.lines(Paths.get(fileName));
			//strStream.forEach(line -> System.out.println(line));			
			strStream.filter(line -> !line.startsWith("refer")).map(String::toUpperCase).forEach(line -> System.out.println(line));
			strStream.close(); // if you didnt close this, it will show the wanring that resource is never closed
		}catch(Exception e){
			e.printStackTrace();
		} //OP: HELLO  WORLD  LEVEL
		

	}

}
```