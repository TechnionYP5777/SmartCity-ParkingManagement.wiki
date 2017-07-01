## **Testing**
### How to write a successful test?
Here some helpful tips –
* Test only one code unit at a time
* Write tests for methods that have the fewest dependencies first, and work your way up
* All methods, regardless of visibility, should have appropriate unit tests
* Use @Before and @After annotation - definition and example
[here](http://junit.sourceforge.net/javadoc/org/junit/After.html)
* Don’t make unnecessary assertions
* Make each test independent to all the others
* Use assertions instead of print statements
* Build tests that have deterministic results
* Test negative scenarios and borderline cases, in addition to positive scenarios
* Externalize test data wherever possible
* Create unit tests that target exceptions
* A successful test does not print anything: In a clean run of the tests, you either press the run, make or mvn test, and there is no output.
* You'll find a _TODO_ comment next to every **@IGNORE** comment in the code. The _TODO_ states who should fix the problem. Note that you can also write something like:
@Ignore("Only on sprint 2") @Test public void failingTest() { assert false; }

For more examples and information:
* [first link](http://howtodoinjava.com/best-practices/unit-testing-best-practices-junit-reference-guide/)
* [second link](https://stormpath.com/blog/7-tips-writing-unit-tests-java)
* Check out Oren Afek's project [here](https://github.com/orenafek/MetaTester)

### How to run tests?
1. Go to parent directory of the project	
2. Run 'mvn test' . This will run all unit testing that was written.

### How to ensure commit?
We will use **Travis** to compile and run our unit tests on every commit that each team member will execute. 

If the build fails, the author will get notification, and will fix the bug. Thanks to that we will guarantee propriety
of the code.


## **Code Coverage**
As a team, we decided that the minimum code coverage set by us is **75**%. 

We use **CodeCov** to check our code coverage.

We will mention that testing JavaFX applications will exclude from our goals, due to workload. Those tests Will be performed
manually in order to check usability and integration of GUI screens.
