The [official documentation](http://spockframework.github.io/spock/docs/1.0/interaction_based_testing.html) is excellent, definately worth reading in its entirety. 

Some important points:  
1. Learn scoping (methods mocked in a given block can be overwritten by those in a then block)  
2. Spies = partial mocks. Very useful, also can be a crutch for poor code  
3. Stubs can be more than just a simple value return. Learn about computing and stacking/chaining stubs  
4. Don't bother testing your stubbed values, that's like asserting 1 == 1 and can confuse subsequent developers  