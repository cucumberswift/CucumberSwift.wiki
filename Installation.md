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

#### XCode
After you install CucumberSwift open the info.plist file of your **test** target. You'll want the set the `Principal Class` to `CucumberSwift.Cucumber`. If you prefer editing your plists from source it should look like this:
```xml
	<key>NSPrincipalClass</key>
	<string>CucumberSwift.Cucumber</string>
```

![image](https://github.com/Tyler-Keith-Thompson/CucumberSwift/blob/master/CucumberSetup.gif)


#### How to set up my gherkin
Drag and drop your `Features` folder into your **test** target. Please make sure to create a folder reference, not a group.

#### My folder isn't called "Features", what do I do?
Not to fear! Info.plist is here! Just set the `FeaturesPath` property to the relative path to your folder. (Defaults to: Features)

NOTE: This is a case sensitive search