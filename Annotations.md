[Spock Annotations](#spock-annotations) 

## [Tools](#tools) 
#### @FailsWith  
Another way of catching exceptions.   
`@FailsWith(NullPointerException)`  
`@FailsWith(value=NullPointerException, reason="oops")`

#### @Shared  
Variables (and closures) defined outside a feature are not available for use inside a feature. The @Shared annotation may be used to pass each feature a reference to its variable. The variable is not re-instantiated for each feature, so you should avoid modifying @Shared variables.  This annotation can be used within trait extensions as well.

#### @Unroll  
By default, the results of a parameterized test are shown in the results under a single title heading.  This annotation can be used to tell your IDE to give each iteration its own title heading.  Your title can reference data from each iteration. In Eclipse, if two iterations end up sharing a title their results will be grouped under that title.  If your title is static (makes no reference to iteration variables) an iteration count will be appended to the title.

If @Unroll is applied to the Spec Class every parameterized feature will expand its results. Feature level @Unroll annotations will supercede the Spec Class annotation (and a feature level unroll that references an unchanging variable can then 're-roll' that Feature).

Data can be accessed using a limited (and slightly modified) form of GString. Parameters from the where: block can be directly accessed `@Unroll("Testing with #myVar1")`. Non-void methods without parameters can be called `@Unroll("Testing list with size #myList.size()")`.  Variables held within a parameter fall within that specification `Testing person #person.name`, although it should be noted that Groovy implicitly turns `person.name` into `person.getName()` (`person.@name` directly accesses the name variable).

TLDR: Use @Unroll("") to separate your test iterations, and generate a title (preferably a unique title) from that iteration's data.  Feel free to use data accessing methods as you do so.

#### @Use  
Adds a category to the scope of a feature or spec class.  A category is a class full of static methods.
Here is an example straight from Spock's GroovyDocs.
    
    class ListExtensions {
        static avg(List list) {
            list.sum() / list.size()
        }
    }

    class MySpec extends Specification {
        @Use(listExtensions)
        def "can use avg() method"() {
            expect:
                [1, 2, 3].avg() == 2
    }
        
#### @AutoCleanup  
Can be used to change the default cleanup method called at the end of each iteration. Normal Spock behavior is to call .close() at the end of each test iteration on any object with said method.  This annotation can be used to change the default cleanup method, as well as hide exceptions thrown during cleanup.  
`@AutoCleanup(true)` Hides exceptions thrown during cleanup  
`@AutoCleanup("dispose")` .dispose() will be called (if it exists) instead of .close()  
`@AutoCleanup(value="dispose", quiet=true)` Both functionalities are used

#### @Timeout  
Most useful for functional tests involving external services and data sources. Can be applied at the spec class (in which case it applies to each feature as a whole) or feature level.  When applied to a parameterized feature the timer is reset for each iteration.  
`@Timeout(5)` the default timeframe is seconds  
`@Timeout(value = 500, unit = MILLISECONDS)`

## [Test Selection](#test-selection) 
#### @Ignore  
Any Spock feature with this annotation will not be run.

#### @IgnoreRest  
If this annotation exists in a Spec Class only the features with this annotation will be run

#### @IgnoreIf  
This annotation will not be run if its closure evaluates to true. It can access java system properties, your java version, and environment variables.  It can't be used to dynamically determine which tests to run.  
`@IgnoreIf({myStaticBoolean})`

#### @Requires  
The inverse of @IgnoreIf, will run when it's closure evaluates true under Groovy truth.  
`@Requires({myStaticBoolean})`

## [SpockDoc](#spockdoc) 
Note: SpockDoc is not the name of these annotations, but I think it's catchy.  These annotations have no functional use beyond documentation.  That being said, documenting your unit tests is vital as they can persist for extended periods of time without maintenance or upkeep.

#### @Title
Intended to provide an easier read title for the Spec Class.  

    @Title("This class tests this other class")  
    class myClassForTestingThisOtherClass extends Specification {

#### @Narrative  
Intended to provide a description of the Spec Class

    @Narrative("""
    This is a 
    multi-line description
    of my class.
    
    Written by Alex""")
    class myClass() extends Specification {
    
#### @Issue  
Intended to reference an issue in an external tracking system.
    
    @Issue("http://my.jira.com/ABCD-4455")
    class mySpockTest extends Specification {
        @Issue("http://my.jira.com/ABCD-5577")
        def "Regression testing this issue because of xyz"() {

#### @Subject  
Intended to reference classes related to this Spec Class. I use it to explicitly state which class is being tested by this Spec Class. It can also be applied to variables.

    @Subject(Person.class) // Note: .class is implied by groovy and not needed
    def "This class verifies Person construction"() extends Specification {