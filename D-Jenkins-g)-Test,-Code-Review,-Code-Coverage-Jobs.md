## Plugins needed
* Cobertura ( -for code coverage)
* PMD programming mistake detector (- for code review) aka Warnings Next Generation plugin
* Build pipeline  1.5.8 very old, has issues ( - may instead use others pre-installed)

## Test

Test runs (unit) tests provided by the code developers.
This test functionality for various pieces.

### Job setup

A Git job

Maven goal: test

Add a  Post build actions

Select Publish Junit test result report Test report XMLs 

Set target as : target/surefire-reports/*.xml

Save

To view test results in graphical format, may need to have at least 2 builds( and right plugin)

## Code Review

Needs the pmd plugin installed

### Job Setup

Trigger previous job

Build step: maven 

Add goal: -P metrics pmd:pmd

The warnings will be available in a file called pmd.xml, which you can view, 

But it is better to view these graphically, so add a post build step

Add a Post Build Step 

* Select ( Assuming pmd is installed) “Record compiler warnings and static analysis results” 

* In the tool, select pmd

* Provider the location of data as: **/pmd.xml

To Test, rerun the job and look for the pmd exrtries added to view issues.

You may then, if needed( red warning) return report to the developer who wrote the code.

## Code Coverage

Determines the % of code covered by tests. The more tests the better the code is likely to be

### Job setup

Add job, dependant on previous step

Add git source

Add maven and Maven goal 

Goal:  cobertura:cobertura -Dcobertura.report.format=xml

Add post build step:

Select Publish Cobertura Coverage Report

Set target: **/target/site/cobertura/coverage.xml




