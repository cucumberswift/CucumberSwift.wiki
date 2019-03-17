A colleague of mine wrote <a href="https://github.com/nallick/UIUTest" target="_blank">UIUTest</a> which allows for UI testing in a unit testing bundle. It drastically speeds up UI tests but gives a lot of the same functionality, like making sure elements are not covered, able to be tapped etc...

So in many of our projects that have to function at a large scale and have quite a bit of gherkin we combined CucumberSwift and UIUTest for some really cool results!

SETUP:

Podfile:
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