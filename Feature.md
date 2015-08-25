## [Feature](#feature)  
### [Setup](#setup)  
#### setup:  examples
Used for constructing and setting up the class under test.  It can also be used to setup mocks and/or spies.
#### Limitations  
Personal preference; keep parameters and other test data in the where: block, mixing them across two blocks is bad for readability.  Most importantly, be consistent across all your Spock tests.


### [Test](#test)  
A test can conceptually be split into two parts stimulus and response.  The stimulus is the action or method call taken that the feature is testing.  The response is the result of that action that we will evaluate.  Oftentimes the stimulus and response stem from the same line of code, but it is also possible for them to exist separately.  

#### [Expect:](#expect)  examples
There is no state involved with java's Integer.parseInt(String ...) method, the stimulus and response occur simultaneously  
#### Limitations  
Cannot test thrown exceptions.  Cannot have sequential expect: blocks (although expect: blocks can sandwich when:&then: block pairs)

#### [When: / Then:](#when-then)  examples
Void methods, or methods that affect an object's state without returning the object (List.remove(Object ...) for example), will need to evaluate the response separately from the stimulus by accessing attributes on a reference to the original object. This style is also appropriate for testing methods that modify a database.  Mocks defined in the then: block overwrite mocks defined in the spec class' setup method (note: not to be confused with the feature's setup block)
#### Limitations  
when: must be followed by then:, then: must be preceded by when:. Unlike the expect: block, when & then block pairs may exist sequentially, this can be useful for testing an object's state through a sequence of state changes. Of these two blocks, Mocks and spies must be defined within the then: block.


### [Cleanup](#cleanup)  
#### cleanup:  examples
The cleanup block is typically used when accessing external data sources, where state is stored in a more permanent manner.  This method is called once at the end of each iteration in its feature.  It it topically related to the @AutoCleanup annotation.
#### Limitations  
There can be at most one cleanup: block, it must be defined before the where: block, and after all test blocks.


### [Parameterize](#parameterize)  
#### where:  [examples](https://github.com/ScientificMethod/SpockExamples/blob/master/SpockExamples/src/test/Parameterizations.groovy)
Parameterization is the separation of test data from test logic. It's the first step in writing tests focused on methods, instead of individual scenarios.  Most importantly it makes maintenance & refactoring easier by eliminating copy-paste code.  Unlike jUnit, Spock's framework was built with this functionality in mind.  
#### Limitations
There can only be one where: block per feature, and it must be the last written block.  
Void methods cannot be called within it (.with{ } is a good way to circumvent this).  
Eclipse cannot debug within a where block (again, .with { } is a good way to circumvent this).


### [Assertions](#assertions)  


### [Exceptions](#exceptions)  