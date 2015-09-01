There are many individuals with more experience than I that have talked about this topic at length, so I'll keep this short and sweet.

Spock is flexible enough to work under nearly any testing approach you can think of.  My applied understanding of Behavior Driven testing is that tests are built at the method level, not at the level of each individual test point.  

If you have a method that accepts a few ints as parameters. You need to test at minimum: a negative number, zero, a positive number, your most extreme expected upper and lower range, +(-) 1 your most extreme upper and lower range, and finally a number you would typically expect.  8^(# parameters); in our example, a basic jUnit test would need 512 tests to avoid a coverage gap.  That's a lot of duplicate code, assuming you don't write a miniature testing framework to parameterize the testing of that method.  And if you do, hopefully your company has a standardized approach to parameterizing your unit tests. Otherwise the time investment required for updating the multitude of unfamiliar test formats will encourage some developers to be less stringent in their testing.

The end result of tests based in a spartan testing framework is a project littered with additional testing frameworks, external and internal.
***
Jumping back to our example, lets see what Spock can do with our 512 tests.

    @Shared
    Set BASE_INT_VALUES = [-100, 0, 100] //
    def "int example"(Set<int> outerExpected, int firstInt, int secondInt, int thirdInt) {
        expect: // Test method
        where:
        outerExpected = [-1, 0, 10, 11] // Assuming our expected range is 0-10
        [firstInt, secondInt, thirdInt] << GroovyCollections.combinations(
                [(outerExpected + BASE_INT_VALUES)*3])
    }

Since our test logic and test data is separated it's quite easy to test method by method, passing data that is expected (and unexpected) by our user specifications.  BASE_INT_VALUES also hints at our ability to selectively share code and data across tests within a testing class (traits can be used to share data between spec classes).