# Setting Up the Config
1. Right-click on the “TimothyCopeIos” project and then select “Add” → “New File…”
1. Select “Misc” → “Application Configuration File”
1. Name the file App and then select “New”
1. Replace the contents of the App.config file with:
````cml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<appSettings>
  <add key="deviceIdentifiers" value="deviceID"/>
  <add key="bundleId" value="com.timothycope.ios"/>
</appSettings>
</configuration>
````
1. Select “Build” → “Build All”
1. Select “View” → “Pads” → “Unit Tests”
   1. Alternatively you can switch to the “Test” view
1. Find the test, “ExampleTest”
   1. It should now read `ExampleTest("deviceID")`

## Running the Tests
The Setup() in TestBase.cs relies on the app being already installed on the target system as well as being instrumented.
1. Replace “deviceID” in the App.config with the ID of your device (either physical or simulated, or both (separated by a comma)
1. Select “Build” → “Rebuild All”
Right-click on your test in the “Unit Tests” pane and then select “Run”
1. You will see the Test turn red (fail), yellow (skip/ignore) or green (pass) in the “Unit Tests” pane. You can get more detail by looking at the “Test Results” pane (“View” → “Pads” → “Test Results”)