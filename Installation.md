#### Cocoapods
Add this line to your podfile:
```ruby
    pod 'CucumberSwift'
```

#### Carthage
Add this line to your cartfile:
```ruby
    github "Tyler-Keith-Thompson/CucumberSwift"
```

#### How to set up my gherkin
Drag and drop your `Features` folder into your **test** target. Please make sure to create a folder reference, not a group.

#### My folder isn't called "Features", what do I do?
Not to fear! Info.plist is here! Just set the `FeaturesPath` property to the relative path to your folder. (Defaults to: Features)

NOTE: This is a case sensitive search

#### How to set up my swift
Check out the [getting started guide](https://github.com/Tyler-Keith-Thompson/CucumberSwift/wiki/How-do-i-use-it) for help setting up your swift code.