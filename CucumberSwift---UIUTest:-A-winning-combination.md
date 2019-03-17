A colleague of mine wrote <a href="https://github.com/nallick/UIUTest" target="_blank">UIUTest</a> which allows for UI testing in a unit testing bundle. It drastically speeds up UI tests but gives a lot of the same functionality, like making sure elements are not covered, able to be tapped etc...

So in many of our projects that have to function at a large scale and have quite a bit of gherkin we combined CucumberSwift and UIUTest for some really cool results!

### SETUP:

#### Podfile:
```ruby
def shared_pods
    #production pods go here
end

target 'App' do
  use_frameworks!

  shared_pods
end

target 'AppUnitTests' do
  use_frameworks!

  shared_pods
end

target 'AppCucumberTests' do
  use_frameworks!
  inherit! :search_paths
  
  shared_pods
  pod 'UIUTest'
  pod 'CucumberSwift'
end
```

#### XCode Setup
When adding your `AppCucumberTests` target make sure to add it as a `Unit Testing Bundle`

Same thing, PrincipalClass in `Info.plist` of `AppCucumberTests` gets set to `CucumberSwift.Cucumber`. There's always a weird tendency for people to lowercase the name of their features folder so the plist should also contain  `FeaturesPath` with the relative path to the folder (in our case `specs/features`)

#### Magic Happens Here
The `AppCucumberTests.swift` file looks something like this
```swift
import XCTest
import UIUTest
import CucumberSwift

@testable import App

class Findme { }

extension Cucumber : StepImplementation {
    public var bundle: Bundle {
        return Bundle(for: Findme.self)
    }

    public func setupSteps() {
        BeforeScenario { _ in
            UIViewController.initializeTestable()
        }
        AfterScenario { _ in
            UIViewController.flushPendingTestArtifacts()
        }
        setupEnrollmentTests() //this is a method that lives in a different file with the Given(regex, closure) syntax. These setup methods usually contain all the implementation needed for a .feature file
    }
}
```

#### What was the result?
We saw a huge performance increase using this over XCUITest but got the same value for those tests. At the time we went from about 20 minutes of UI test execution time to about 2 minutes. We chose not to mock our dependencies which is why these tests didn't run in a matter of seconds.