## [Methods](#methods)  
These methods are equivalent to JUnit's similarly named annotations.  They're a good place for any setup or cleanup logic shared by all your Features (tests). The examples repository has a [spec class](https://github.com/ScientificMethod/SpockExamples/blob/master/SpockExamples/src/test/SpecificationMethods.groovy) dedicated to the use of these examples.

### [setupSpec](#cleanup)  
Called once, at the beginning of the Spec class.

### [cleanupSpec](#cleanupSpec)  
Called once, at the end of the Spec class.

### [setup](#setup)  
Called once, at the beginning of every Feature.

### [cleanup](#cleanup)  
Called once, at the end of every Feature.