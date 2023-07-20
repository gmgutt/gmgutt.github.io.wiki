# Unit Testing

---
## BLOT

To ensure high quality software and prevent regressions, write and run unit tests to verify:
- Public behavior
- Quickly
- Automatically
- Hermetically
- During build of deployable artifact

---
## What is a Unit Test

Good Question

---
## Key Trade-offs

It depends
- speed of feedback
- cost of development
- accuracy of results

---
## Structure of a Test
- arrange, act, assert
- verify behaviors 
- one behavior per test
  - at times (erroneously) interpreted as “single assert”
- verify through the public interface
- avoid logic
- DAMP not DRY
- keep test code separate from production code


---
## Libraries
- C#
  - xUnit
  - NUnit
  - MSTest

- Java
  - Junit
  - TestNG

---
## Test Doubles

- Mocks
  - Can be viewed as a behavior verification double
- Fakes
  - Intended to encapsulate logic of real system
- Stubs
  - Provide 
- Spies
  - 

---
## What is a Unit?

---
### Size
- small, one process
- medium, one machine, multiple processes
- large, multiple machines

### Scope
- “unit”
- “integration”
- “system”
- “end-to-end”

### Mix
- pyramid 
- ice cream cone
- hourglass
- trophy

See for detail
- https://martinfowler.com/articles/2021-test-shapes.html

---
## Additional Topics

### Focus
- contract
- consumer-driven contract
- fuzzing
- property

### TDD
- test first
- BDD
 - gherkin, cucumber 

### Quis custodiet Ipsos custodes 
- code coverage
- mutation tests  

---
## Resources
- Testing on the Toilet https://testing.googleblog.com/
- https://martinfowler.com/articles/practical-test-pyramid.html
- https://abseil.io/resources/swe-book/html/toc.html
