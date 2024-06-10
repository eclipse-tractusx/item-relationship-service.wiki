## Java Style Guide
We generally follow the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).

## Module structure
The entire build is driven from a Maven file, itself run from a single Dockerfile.

### Modules:

Refer to [Source Layout](https://github.com/eclipse-tractusx/item-relationship-service/blob/main/README.md#source-layout). 

## Unit and functional Testing

### General Unit testing
* Code coverage >= 80%
* Writing methods which provide a response to be better testable (avoid void if feasible). 

###  TUT Technical unit tests (Unit Testing Objectives: (TUT technical unit tests))

* Isolating code section, if possible
* Verify the correctness and the proper functioning of the code
* Test every function, method and procedure
* Find bugs early on
* Fix bugs directly in development mode and not afterward to save costs
* The code base is understandable to any developer
* Changes could be made quickly without any fear of breaking something
* Focus on reusability of code wherever possible