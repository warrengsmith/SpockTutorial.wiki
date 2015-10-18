Welcome to the SpockTutorial wiki!

The long term goal of this project is to provide code examples for most of the cases you would need to cover during unit testing of a Java/Groovy polyglot project.

The code hosted here is being explained at my Spock tutorial located at https://javaunittesting.wordpress.com/spock/

You can download all the example code shown here from my Github site at [https://github.com/warrengsmith/spocktutorial](https://github.com/warrengsmith/spocktutorial)

---
# 1. Spock Overview #

## 1.1 What is Spock ##

- Spock is a testing and specification framework
- It's written in the Groovy language
- It can be used to test Groovy or Java code
- It's stable and well developed and has been around since 2008
- It works seamlessly with JUnit and is compatible with most IDEs
- It has similar capabilities to JMockit in that it can perform both assertions and mocking and stubbing

&nbsp;

---
## 1.2 Why use Spock? ##
- It's fairly easy to learn and use Spock versus other testing tools
- It provides intuitive mocking and stubbing without having to use a 3rd party library like Mockito, PowerMock etc.
- Allows you to write tests that read more like English sentences
- Provides syntax and structure that makes the tests more understandable
- Allows us to write tests in a behavior driven development style
- We can test more source code while writing less test code
- Tests are easily data driven (this is a very powerful feature of Spock)
- You get to learn the Spock framework and the Groovy language
- It uses a JUnitRunner (called Sputnik) that integrates with all modern IDEs to make running tests easy
- Can use all the same IDE tools (like eclEmma for coverage) that JUnit uses

&nbsp;

---
## 1.3 But what about Groovy and its Syntax? ##
- Think of Groovy as Java on steroids or a superset of Java
- Most Java program code is also syntactically valid Groovy
- The learning curve of Groovy is relatively flat if you already know Java
- To start Spock testing only requires a small amount of Groovy knowledge
- Groovy code is compiled into Java bytecode and runs on the same JVM
- You can make calls to Groovy classes from Java code (if you have the Groovy jar in your classpath)
- You can call Java classes from Groovy (which is what Spock does when we use it to test Java classes)
- Groovy is a well established Object Oriented programming language for the Java platform hosted by Apache.

&nbsp;

---
## 1.4 Are there any disadvantages? ##
- Spock tests run slightly slower than native Java JUnit tests (*but that is not really attributable to Spock as much as it is to Groovy and it's still really quick*)
- IDE support (at least with Eclipse) is not quite as good for Spock as Java based tools, but it's good enough

&nbsp;

---
# 2. Installing Spock #
There are multiple ways to use Spock. Some are:

1. As part of a Gradle build
2. In a Maven project
3. In an Eclipse project (which is what I did for this tutorial)
4. On the web using the Spock Web Console (a good place to learn)

I used a simple eclipse java project to build some classes and demonstrate Spock capabilities. To get started , all that I needed was to create an Eclipse Java project, and put the Groovy and Spock JARs on the classpath. I created a `testLib` folder placed the JARs in there and then added them to the classpath:

[code language="xml"]

	<classpathentry kind="lib" path="testlib/groovy-all-2.4.3.jar"/>
	<classpathentry kind="lib" path="testlib/spock-core-1.0-groovy-2.4.jar"/>

[/code]

For mocking of concrete classes, you would also need to add the following JARs to the testLib folder (but if you don't mock concrete classes, then you won't need these). The nice thing is that if you don't have them and the test code fails while trying to create a mock, Spock will tell you which JAR to download and add to your classpath.

[code language="xml"]

	<classpathentry kind="lib" path="testlib/cglib-nodep-3.1.jar"/>
	<classpathentry kind="lib" path="testlib/objenesis-2.2.jar"/>

[/code]

&nbsp;

---
# 3. A Simple Java Class for Testing #
Here we have a Java program that prints the numbers from 1 to 100, but for multiples of three it prints “Fizz” and for multiples of five it prints “Buzz”. For numbers which are multiples of both three and five it prints “FizzBuzz”. This implementation of the FizzBuzz problem contains a function `fizzBuzz(final int number)` that lends itself well to demonstrating very simple Spock tests on functions.

## 3.1 FizzBuzz Class ##

[code language="java"]

package com.jalamor.spock.java;

/**
 * FizzBuzz program prints the numbers from 1 to 100, but for multiples of three
 * it prints “Fizz” and for multiples of five it prints “Buzz”. For numbers
 * which are multiples of both three and five it prints “FizzBuzz”.
 * 
 * @author Warren Smith
 */
public class FizzBuzz {

	/**
	 * Loop from 1 to 100 and call the fizzBuzz function for each number,
	 * printing the result to the console
	 * 
	 * @param args
	 */
	public static void main(String args[]) {
		for (int number = 1; number <= 100; number++) {
			System.out.println(fizzBuzz(number)); 
		}
	}

	/**
	 * Method fizzBuzz. 
	 * 1. initialize a place to append our results
	 * 2. if the number divides by 3 exactly, append 'Fizz'
	 * 3. if the number divides by 5 exactly, append 'Buzz'
	 * 4. if it did not divide by 3 or 5, append the number
	 * 5. return the result (either "Fizz", "Buzz", "FizzBuzz", or the number passed in)
	 * 
	 * @param number
	 * @return String
	 */
	public static String fizzBuzz(final int number) {
		StringBuilder result = new StringBuilder();
		result.append((number % 3 == 0) ? "Fizz" : "");
		result.append((number % 5 == 0) ? "Buzz" : "");
		result.append((result.length() == 0) ? number : "");
		return result.toString();
	}
}

[/code]

**Note:** For those of you who may be interested in Groovy, at the end of this tutorial in Appendix - A, there are two more versions of the FizzBuzz program, both written in Groovy (one being somewhat Java like, and the other more idiomatic Groovy).

&nbsp;

---
## 3.2 Simple JUnit4 Test ##
Before we look at Spock, I thought it might be useful to see how we would test one case of this function using simple JUnit. It's all very straight forward using the `assertEquals()` method. The following class shows how we would test the function passing 3 and expecting "Fizz" as the result:

[code language="java"]

package com.jalamor.spock.example;

import org.junit.Assert;
import org.junit.Test;

import com.jalamor.spock.java.FizzBuzz;

public class FizzBuzzTestWithJUnit {

	@Test
	public void testFizzBuzzWith3() {
		String result = FizzBuzz.fizzBuzz(3);
		Assert.assertEquals("Expect the word 'Fizz' to be returned", "Fizz", result);
	}
}


[/code]

The problems with this (are:

1. It's not particularly easy to understand what's being tested (for a non technical person)
2. If you wanted to test all cases for the `fizzBuzz(int)` method with integers 1 through 15, you have to write 15 separate JUnit tests (there is no good solution for parameterized testing using JUnit and Java).

We'll now see how to structure Spock tests and how much improved this test could be if written with Spock.

---
# 4. Spock Specifications #
In Spock you write Specifications that describe expected features in the code under test, which is called the System Under Specification. The general structure of a Specification is:

[code language="groovy"]

    class ExampleSpec extends Specification {
       // fields - holds data you need to setup for your tests
       // fixture methods
       // feature methods
       // helper methods - used by fixture methods to help put them in required state for a feature test
     }

[/code]

Fields and helper methods are self explanatory, so I won't really discuss them any further. What we will demonstrate is:

- Briefly how to define fixture methods to get the system into the correct state to execute a feature method.

- In depth how to define feature methods to execute feature methods in a fixture and assert that the results are correct.

&nbsp;

---
## 4.1 Fixture Methods ##
In JUnit4 there are annotations you can add to JUnit methods to perform actions before and after each test. Also you can perform set up and tear down of expensive or shared objects that persist across all tests. Spock does not have these annotations, but it does have fixture methods that are used for the same purpose. They are:

1. `setup()` method in Spock is similar to annotating a JUnit method with `@Before`. The code you put here executes every time before each feature method.

2. `cleanup()` method in Spock is analogous to using the `@After` annotation on a JUnit method. Code placed here runs after every feature method.

3. `setupSpec()` method in Spock is similar to JUnit `@BeforeClass` annotation on a static method. This is for objects you want to create once and persist across all tests.

4. `cleanupSpec()` method in Spock is similar to Junit `@AfterClass` annotation on a static method. It's used to tear down and clean up objects that were created for the test class.

&nbsp;

---
## 4.2 Feature Methods ##

The description of a feature starts from a specific snapshot of the System Under Specification and any collaborators and is called a fixture. This is the equivalent of a JUnit test.

Within a test fixture, Spock divides its methods into code blocks. These blocks are unique to Spock (they are not a part of Groovy JDK). Each block starts with a label and extends to the beginning of the next block. There are six kinds of blocks. Depending on what you are trying to test it is unlikely that you will need all of these blocks in every test:

1. `setup` the label for this block is optional and if not present results in an implicit set up block. We can also use the alias label `given` which can result in more readable test specifications. This block is where we prepare test fixtures prior to testing.

2. `when` block describes a stimulus and actually invokes the code under test. A `when` block is always followed by a `then` block.

3. `then` block describes the expected responses such as conditions, exceptions and interactions and always follows a `when` block (i.e. they always appear in pairs) and you can have multiple pairs of them if required. The `when` and `then` blocks are more useful when the fixture is trying to describe side effects of the system under specification.

4. `expect` blocks generally contain conditions and are useful when it is natural to describe a stimulus and expected response in a single expression (as it would be with any true function that has no side effects). They can be used to replace `when` and `then` block pairs for functions.

5. `cleanup` block can only be followed by a `where` block and cannot be repeated. It is used to clean up any resources and is executed even if a previous part of the feature method created an exception.

6. `where` block always comes last in a fixture method and may not be repeated. It is used to write data-driven test features and we will demonstrate this a little further on.

&nbsp;

---
### 4.2.1 Example Specification using `expect` block ###
In the example specification shown below, there are no collaborators (it is self contained) and the System Under Specification (the Java class) is static and public, so the fixture is simple `FizzBuzzJava.fizzBuzz(int x)` and requires no setup block.

Since the `fizzBuzz(int x)` method is a true function (i.e. it returns a value and has no side effects), it is preferable (and easier) to use the `expect` block alone instead of a `when` and `then` block pair. The `expect` block allows us to test in a single expression. This saves some coding time and is shown in this class which tests the function with values 1 and 3:

[code language="groovy"]

package com.jalamor.spock.example;

import com.jalamor.spock.java.FizzBuzz;

import spock.lang.Specification

public class FizzBuzzTestWithSpock extends Specification {

	def'FizzBuzz test for 1'() {
		expect: '1 when 1 is passed'
		FizzBuzz.fizzBuzz(1) == '1'
	}

	def'FizzBuzz test for 3'() {
		expect: 'Fizz when 3 is passed'
		FizzBuzz.fizzBuzz(3) == 'Fizz'
	}
}

[/code]

What is notable about this test class?

- The class extends from `spock.lang.Specification`
- There is a lack of semi-colons because generally Groovy does not need them
- The Strings are denoted by single quotes (in Groovy, Strings can be defined with double or single quotes, but double quotes allow for String interpolation and it is generally considered best practice to use single quotes unless you are using that feature - for more information see [http://grails.asia/groovy-string-tutorial](http://grails.asia/groovy-string-tutorial "http://grails.asia/groovy-string-tutorial")). :
- The test method name is surrounded by quotes (it's a String) and contains spaces making it more readable (e.g. `'FizzBuzz test for 1'()`)
- The test method has no access modifier unlike in Java where it would need to be public. This is because in Groovy all methods are public by default.
- The `def` keyword is used here as a replacement for a type name in Java. We use `def` in Groovy when we don't know or care about the return type of the method (which is typical in test cases). In this case we could have used `void`, just like Java and it would work, but this is more Groovy.

&nbsp;

---
### 4.2.2 Example Specification using `when` and `then` blocks ###
The test fixtures shown here are functionally similar to those above, but use `when` and `then` blocks instead of the `expect` block. This tests values 3 and 5:

[code language="groovy"]
    package com.wgs.java.examples
         
     import spock.lang.Specification
     
     class FizzBuzzJavaWhenThenExampleSpec extends Specification {
            
         def 'FizzBuzz test for 5'() {
             when: 'When 5 is passed'
             def result = FizzBuzzJava.fizzBuzz(15)
          
             then: 'Result is Buzz'
             result == 'Buzz'
         }
         
         def 'FizzBuzz test for 15'() {
             when: 'When 15 is passed'
             def result = FizzBuzzJava.fizzBuzz(15)
          
             then: 'Result is FizzBuzz'
             result == 'Buzz'
         }
     }

[/code]

Since `FizzBuzz(int)` is a true function, the `expect` block is a better choice, but for testing methods that have side effects (such as adding an element to a collection, the `when` and `then` blocks are essential). Consider this example:

[code language="groovy"]
    package com.wgs.java.examples
     
     import spock.lang.Specification
     
     class ListChangeWhenThenExampleSpec extends Specification {
            
         def list = ['a', 'b', 'c', 'd']
     
         def 'Initial list size should be 4'() {
             expect:
             list.size() == 4
         }
     
         def 'Adding items to the list changes its size'() {
             when: '4 elements are added to the list'
             list.add('e') // Java like syntax
             list.add 'f' // dropping unnecessary parentheses
             list.add "g" // using double quotes
             list << 'h' // using Groovy overloaded left shift operator 
     
             then: 'expected size is 8'
             list.size() == 8
         }
     }

[/code]

&nbsp;

---
### 4.2.3 Example Specification using `setup` block or it's `given` Alias ###
To show how a setup block might be used I have slightly modified the code from the last example and created a new class with three fixtures. The first shows an example ogf a `setup` block, the second a `given` alias and the third an implicit setup:

[code language="groovy"]
    package com.wgs.java.examples
     
     import spock.lang.Specification
     
     class ListChangeSetupExampleSpec extends Specification {
     
         def 'Adding an item to a list changes its size using setup block'() {
             setup: 'initial list with 4 items' // explicit setup block
             def list  = ['a', 'b', 'c', 'd']
 
             expect:
             list.size() == 4
 
             when: '1 element is added to the list'
             list << 'e' 
     
             then: 'expected size is 5'
             list.size() == 5
         }
 
         def 'Adding items to the list changes its size using given alias'() {
             given: 'add 4 items to a list' // explicit given alias
             def list  = ['a', 'b', 'c', 'd']
 
             expect:
             list.size() == 4
 
             when: '1 element is added to the list'
             list << 'e' 
     
             then: 'expected size is 5'
             list.size() == 5
         }
 
         def 'Adding items to the list changes its size using implicit setup'() {
             def list  = ['a', 'b', 'c', 'd']
 
             expect:
             list.size() == 4
 
             when: '1 element is added to the list'
             list << 'e' 
     
             then: 'expected size is 5'
             list.size() == 5
         }
     }

[/code]

&nbsp;

---
### 4.2.4 Example Specification using the `old()` Method ###
In the examples above, we needed to hard-code the expected size of the list. In a simple example this is not a problem, but what if the initial list created is changed or is in an unpredictable state by the time we get to our `when` block? The test will no longer work unless we also change the expected result and know exactly what to set it to. This can be brittle in some cases. There is a solution in the form of the `old()` method. Here's an example:

[code language="groovy"]

    import spock.lang.Specification
 
     class DemonstrateOldMethodSpec extends Specification {
 
         def list = ['1','2','3','4']
   
         def "test that size is 4"() {
             expect:
             list.size() == 4
         }
 
         def "Add two elements to the list and expect that it now has two more than it did before"() {
             when:
             list << '5'
             list << '6'
 
             then:
             list.size() == old(list.size()) + 2 
         }
     }

[/code]

In this test, we don't need to know that the expected size is 6. All we need to know is that we added 2 elements and the size should now be two more than it was prior to the `when` block being executed. This works because the `old()` method in the `then` block is evaluated before the preceding `when` block is executed. Note that this method can only be used in a `then` block.

&nbsp;

---
# 5. Data Driven Testing in Spock #
You might have looked at some of the simple Spock Specifications above and thought that it doesn't have much of an advantage over regular JUnit testing, but Spock has some extra features that really make it shine. One of them is data-driven testing features.

What we really wanted to do with our FizzBuzz test fixtures is execute the same test over and over again with different inputs and expecting different results. What if we could write a single simple test, then give it a bunch of known inputs and expected outputs instead of having to write similar test fixtures over and over?

&nbsp;

---
## 5.1 Data Driven Test Specifications using `where` Block ##
The specification below introduces the `where` block and the `@Unroll` annotation to significantly shorten the code required while at the same time increasing the number of test fixtures being executed.

In a test fixture, the `where` block always comes last and may not be repeated. It is used to write data-driven feature methods.

In this case, we have a column for *x* values that we will substitute as the int being passed to the function `FizzBuzzJava.fizzBuzz(x)`.

We also have a column for *y* values that define the expected results corresponding to each *x* value.

[code language="groovy"]

    package com.wgs.java.examples
         
     import spock.lang.Specification
     import spock.lang.Unroll
     
     class FizzBuzzJavaExample2Spec extends Specification {
     
         @Unroll
         def 'FizzBuzz test for #x expects #y'() {
         
             expect: 'The correct word is returned for number divisible by 3 and 5'
             y == FizzBuzzJava.fizzBuzz(x)
         
             where:
             x  ||  y
             1  || '1'
             2  || '2'
             3  || 'Fizz'
             4  || '4'
             5  || 'Buzz'
             6  || 'Fizz'
             7  || '7'
             8  || '8'
             9  || 'Fizz'
             10 || 'Buzz'
             11 || '11'
             12 || 'Fizz'
             13 || '13'
             14 || '14'
             15 || 'FizzBuzz'
         }
     }

[/code]

**Note:** *You can have as many columns as you want in the* `where` *block. You just define column names and pipe delimited columns as needed. By convention, we use double pipes to separate the expected value from the input (for visual impact), but single pipes will work.*

Here's a test for the Math.max method with three columns:

[code language="groovy"]

    package com.wgs.java.examples
     
     import spock.lang.Specification
     import spock.lang.Unroll
     
     class MathSpecification  extends Specification {
         
         @Unroll
         def 'maximum of two numbers #a, #b is #result'(int a, int b, int result) {
 
             expect:
             Math.max(a, b) == result
 
             where:
             a | b || result
             2 | 3 ||   3
             7 | 4 ||   7
             0 | 0 ||   0
         }
     }

[/code]

&nbsp;

---
## 5.2 The @Unroll annotation ##
The `@Unroll` annotation has the effect of making the individual data driven fixtures visible to the IDE (or reports if running tests as part of a build). If placed at the class level it is equivalent to putting the annotation on every feature method in the specification.

Without it, all iterations would be treated as a single test which would either pass or fail as shown here:

com.wgs.examples.FizzBuzzJavaExample2Spec [Runner: JUnit4]
FizzBuzz test for #x expects #y

With `@Unroll` in place, each iteration is reported on separately and the IDE will report the outcome of each iteration separately.

Not only that, but the name of the test fixture iteration will take on the naming pattern defined for the method (which in this case includes the x value we pass to the method and the y value expected result). So now, your IDE reports the tests like this:
<pre>com.wgs.examples.FizzBuzzJavaExample2Spec [Runner: JUnit4]
FizzBuzz test for 1 expects 1
FizzBuzz test for 2 expects 2
FizzBuzz test for 3 expects Fizz
FizzBuzz test for 4 expects 4
FizzBuzz test for 5 expects Buzz
FizzBuzz test for 6 expects Fizz
FizzBuzz test for 7 expects 7
FizzBuzz test for 8 expects 8
FizzBuzz test for 9 expects Fizz
FizzBuzz test for 10 expects Buzz
FizzBuzz test for 11 expects 11
FizzBuzz test for 12 expects Fizz
FizzBuzz test for 13 expects 13
FizzBuzz test for 14 expects 14
FizzBuzz test for 15 expects FizzBuzz
</pre>
This test Specification really expands a lot on the prior fixtures by covering all values 1 through 15, not just 1,3,5 and 15 and is a lot shorter and very easy to understand.

&nbsp;

---
# 6. Test Failures in Spock #
If a test fixture fails, Spock will give you a nicely formatted visual representation of what went wrong in the console output. In this example I changed the expectation to "Fizz" instead of "FizzBuzz" when the value 15 is passed to the `fizzBuzz(int)` method:
<pre>FizzBuzz test for 15 expects Fizz (marked as failed)

Condition not satisfied:

y == FizzBuzzJava.fizzBuzz(x)
| | | |
| | FizzBuzz 15
| false
| 4 differences (50% similarity)
| Fizz(----)
| Fizz(Buzz)
Fizz

at com.wgs.examples.FizzBuzzJavaExample2Spec.FizzBuzz test for #x expects #y(FizzBuzzJavaExample2Spec.groovy:14)
</pre>
When compared to the standard JUnit console output for the same test failing, it seems to add some clarity, although both tools adequately provide the information you need:
<pre>org.junit.ComparisonFailure: Expect FizzBuzz to be returned expected: but was:
at org.junit.Assert.assertEquals(Assert.java:115)
at com.wgs.examples.FizzBuzzJavaJUnitTest.testFizzBuzzWith15(FizzBuzzJavaJUnitTest.java:30)
at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
at java.lang.reflect.Method.invoke(Method.java:606)
at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
at org.eclipse.jdt.internal.junit4.runner.JUnit4TestReference.run(JUnit4TestReference.java:50)
at org.eclipse.jdt.internal.junit.runner.TestExecution.run(TestExecution.java:38)
at org.eclipse.jdt.internal.junit.runner.RemoteTestRunner.runTests(RemoteTestRunner.java:459)
at org.eclipse.jdt.internal.junit.runner.RemoteTestRunner.runTests(RemoteTestRunner.java:675)
at org.eclipse.jdt.internal.junit.runner.RemoteTestRunner.run(RemoteTestRunner.java:382)
at org.eclipse.jdt.internal.junit.runner.RemoteTestRunner.main(RemoteTestRunner.java:192)
</pre>

&nbsp;

---
# 8 Mocking and Stubbing
## 8.1. Mocks, Stubs and Spies - What's the difference? ##
A **stub** can generally be regarded as a fake piece of code that returns a canned value for a given test or tests. Stubs don't react to anything outside of what's programmed for the test. For example if I am working on a method that is expected to return a bank routing number from a database, I may stub out the real method call `getNextBankRoutingNo()` and create a stub that always returns the value `011000015`. This prevents me from having to make a call the real code that returns a routing number which may be unpredicable or difficult for my test environment to actually do. Stubs allow us to execute our code with specific data and check the expected state against our expectations (i.e. state based testing).

A **mock** on the other hand allow us to check our code interactions and method calls. For example, suppose we know that in our test we expect the `getNextBankRoutingNo()` method to be called twice. With a mock we can check that it was in fact called twice. Not only that, but if the method takes arguments, we can check that the method calls actually receive the expected values in those arguments. This is verification of the behavior rather than the state and is called behavior based testing.

A **Spy** is similar to a mock or stub that only provides a programmed response to a specific method or methods from an otherwise concrete class leaving the original methods as-is. It's like a wrapper to a concrete class in which we can override a behavior of a particular method. In other words, the non-stubbed methods are delegated to a real object and only the stubbed methods overshadow the real methods.

&nbsp;

---
## 8.2 Stub Examples ##

&nbsp;

---
## 8.3 Mock Examples ##

&nbsp;

---
# 9. What Next? #
## 9.1 Where to start? ##
Use the Spock Web Console to try out somesimple tests yourself:
[http://meetspock.appspot.com/](http://meetspock.appspot.com/)

You can also download the project used for this page with all the example code from my Github site [https://github.com/warrengsmith/spocktutorial](https://github.com/warrengsmith/spocktutorial)

Download the Spock Example from Github:
[https://github.com/spockframework/spock-example](https://github.com/spockframework/spock-example)

&nbsp;

---
## 9.2 Spock Resources ##
The reference Spock documentation can be found at [http://spockframework.github.io/spock/docs/1.0/index.html](http://spockframework.github.io/spock/docs/1.0/index.html)

There are decent introductions to Spock at:

- [http://thejavatar.com/testing-with-spock/](http://thejavatar.com/testing-with-spock/)
- [http://zeroturnaround.com/rebellabs/using-spock-to-test-groovy-and-java-applications/](http://zeroturnaround.com/rebellabs/using-spock-to-test-groovy-and-java-applications/)

&nbsp;

---
## 9.3 Groovy Resources ##
Download the Groovy language windows installer (which will get you all the JARs you need) and find documentation at
[http://www.groovy-lang.org/download.html](http://www.groovy-lang.org/download.html)

There's a decent overview of the capabilities and history of Groovy at [http://en.wikipedia.org/wiki/Groovy_%28programming_language%29](http://en.wikipedia.org/wiki/Groovy_%28programming_language%29)

There is a good starter article on how to make Java code more Groovy written by Guillame Laforge at
[http://groovy.dzone.com/news/java-groovy-few-easy-steps](http://groovy.dzone.com/news/java-groovy-few-easy-steps)

Here's another good couple of articles on java.net to whet your appetite:

- [https://weblogs.java.net/blog/driscoll/archive/2012/03/17/quick-introduction-groovy-language-part-1](https://weblogs.java.net/blog/driscoll/archive/2012/03/17/quick-introduction-groovy-language-part-1)

- [https://weblogs.java.net/blog/driscoll/archive/2012/04/14/quick-introduction-groovy-language-part-2](https://weblogs.java.net/blog/driscoll/archive/2012/04/14/quick-introduction-groovy-language-part-2)

&nbsp;

---
# Appendix A - Groovy Versions of FizzBuzz ##
## 1. My Groovy Version of FizzBuzz ##
Here is my version of FizzBuzz converted from Java to Groovy. It is a more lightweight than the Java version coming in at 349 characters instead of 527 characters (almost 33% less code) for the same result (I excluded comments).

It is somewhat similar to the Java version and is very readable but uses a few Groovy constructs for capabilities not found in Java 1.7. Notably the looping construct `(1..100)` which is a number range, the `collect` method and a Groovy `closure` (which is roughly equivalent to a Java Lambda in Java 1.8):

[code language="groovy"]

package com.jalamor.groovy

public class FizzBuzzGroovy {

   static void main (String... args) {
	   (1..100).collect {  // Loop from 1 to 100 and for each number, collect the
		   fizzBuzz(it)    // result of calling the fizzBuzz function using a closure
	   }.each {println it} // then for each element in the collection, print it 
   }

   static String fizzBuzz(num) {
	   String result = num % 3 == 0 ? 'Fizz' : ''
	   result += num % 5 == 0 ? 'Buzz' : ''
	   result == '' ? num : result
   }
}

[/code]

&nbsp;

---
## 2. An even more Groovy Version of FizzBuzz ##
I also found this version (which I converted to a class instead of a script) at <a href="http://www.javaworld.com/article/2074145/core-java/ten-groovy-one-liners-to-impress-your-friends.html">http://www.javaworld.com/article/2074145/core-java/ten-groovy-one-liners-to-impress-your-friends.html</a>. It is even more Groovy and only 164 characters instead of the original 527 (66% less code), although harder to understand since it also makes use of overloaded String concatenation operator and Groovy Strings and does not bother to separate the fizzBuzz function out to a separate method.

[code language="groovy"]
package com.jalamor.groovy

class FizzBuzz2 {
 
    static void main (String... args) {
		(1..100).each{println "${it%3?'':'Fizz'}${it%5?'':'Buzz'}" ?: it }
    }
}

[/code]

&nbsp;

