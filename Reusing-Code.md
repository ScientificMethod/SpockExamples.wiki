## [Feature](#feature)  
If your helper logic is only needed by one test in your entire Spec Class, you're best off avoiding class clutter by assigning the logic to a helper closure defined in the Setup block.

## [Spec Class](#spec-class)  
If your helper logic can be used by multiple tests in your Spec Class, the most simple approach is to create a helper method. Although it is also possible to use the @Shared annotation on a class level closure.

## [Package](#package)  
If your helper logic can be used by multiple test classes, you're best off making use of traits (Groovy 2.3+), Groovy's approach to multiple inheritance. 