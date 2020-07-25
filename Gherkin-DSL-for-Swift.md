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
Given(a: userExists(withName: "John Doe"))
```

Like other forms of Gherkin a `Step` must be embedded in a `Scenario` which in turn is embedded in a `Feature`. If you define a step and do not add it to a `Scenario` that is part of a `Feature` it will not execute. This is once again to help drive towards idiomatic Gherkin.

### Defining Scenarios
Scenarios have a title, optional tags, and a series of steps. They use a function builder (much like SwiftUI) to give a friendly API. That comes with 2 important caveats. The first is you *must* supply some steps in the closure, you cannot define an empty scenario. The second is that function builders are relatively new. This means that error handling around them isn't very friendly yet. If you find yourself seeing an `abort trap 6` or `segmentation fault` error try extracting that code out of the scenario closure, and seeing if you can get it working in isolation, then add it back.

Example:
```swift
Scenario("title") {
    Given(I: print("Hello World!"))
}

//with tags
Scenario("title", tags: ["tag1", "tag2"]) {
    Given(I: print("Hello World!"))
}
```

### Current Limitations
- Running a specific example by line
- Rules
- step datatables