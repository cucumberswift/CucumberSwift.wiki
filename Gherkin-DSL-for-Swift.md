Sometimes there's a preference to keep everything in Swift instead of trying to point to `.feature` files. This has some great advantages in terms of flexibility and friendliness for developers. It also has some tradeoffs. It's important to remember that the value of Gherkin is largely its readability. To that end CucumberSwift's DSL is designed to help drive that readability.

### Where do I describe features?
Ostensibly you should put your feature declarations inside the `setupSteps` method of Cucumber. Example:
```swift
extension Cucumber: StepImplementation {
    func setupSteps() {
        //define features here
    }
}
```

### Defining Steps
Steps in the DSL are defined using an `@autoclosure`. It's important to understand this means you can provide a single void function, but not a closure. This is on purpose because idiomatic Gherkin is 1 line per step. 

Example:
```swift
func userExists(withName: String) { //logic }
//Step definition:
Given(a: userExists(withName: "John Doe")
```

Like other forms of Gherkin a `Step` must be embedded in a `Scenario` which in turn is embedded in a `Feature`. If you define a step and do not add it to a `Scenario` that is part of a `Feature` it will not execute. This is once again to help drive towards idiomatic Gherkin.


### Current Limitations
- Running a specific example by line
- Rules
- step datatables