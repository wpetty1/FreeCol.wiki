## Group 2WC (To The Western Sea)

* **Collin** Peluso
* Dalton **Watts**
* **Cole** Bennington
* **William** Petty

![](http://www.freecol.org/templates/freecol/images/logo.png)

FreeCol

Software Quality Assurance Plan

Version: (4)	Date: (05/16/2018)
 

Document History and Distribution



1. Revision History

* Revision #	Revision Date	Description of Change	Author
* 1		4/16/18         Ran analysis (CodePro)  Collin
* 2		4/30/18         Ran analysis (Jdepend)  Dalton
* 3		5/15/18		Some Documentation	Dalton			
* 4		5/16/18		Wrapping Up Loose Ends	Dalton			
			
			
			
 
TABLE OF CONTENTS

1.  INTRODUCTION	1
2.  TEST ITEMS	2
3.  FEATURES TO BE TESTED	3
4.  FEATURES NOT TO BE TESTED	3
5.  APPROACH	3
6.  PASS / FAIL CRITERIA	5
7.  TESTING PROCESS	5
8.  ENVIRONMENTAL REQUIREMENTS	6
9.  CHANGE MANAGEMENT PROCEDURES	7

----------------------------------

1. INTRODUCTION

1.1 Objectives  

Overall, we aim to generally improve the quality of FreeCol by focusing on the classes that will do the most to affect the program as a whole. Based on our analysis, we have narrowed it down to a few packages contained in the "common" package.

1.2 Testing Strategy 

Please visit our commit log for details. https://github.com/wpetty1/FreeCol/commits/master

1.3 Scope 

We will be using Github for version control, and updating the Software Test Plan as we make further decisions about our approach. 

1.4 ??? (Probably missing due to a typo in the template)

1.5 Definitions and Acronyms 

Cyclomatic Complexity: The number of linearly independent paths in the program's source code. 
Afferent Coupling: The number of classes in other packages that depend upon classes within the package.

----------------------------------

2. TEST ITEMS

Please visit our commit log for details.
https://github.com/wpetty1/FreeCol/commits/master

2.1 Program Modules 

This step was skipped for expediency; Our tests are used in the same way the original tests were.
		
2.2 User Procedures 

This step was skipped for expediency

----------------------------------

3. FEATURES TO BE TESTED

We will be testing the classes with Afferent Coupling greater than 15 (an arbitrary value). Namely: 
* net.sf.freecol.common 
* net.sf.freecol.common.model
* net.sf.freecol.common.util
* net.sf.freecol.common.io
* net.sf.freecol.common.i18n
* net.sf.freecol.common.option 
* net.sf.freecol.common.debug
~around 164 .java files to test
----------------------------------

4.  FEATURES NOT TO BE TESTED

We will be avoiding any methods with complexity over 30 for the time being due to time constraints. We will also not be testing the AI packages due to their deep and subtle impact on the game, and we will not be testing the server packages in order to focus on a single-player experience.

We also will generally not be testing any classes outside of the common package, unless it is related to our new feature, as a result of our chosen scope.
		
----------------------------------

5.  APPROACH

Our original approach to testing was originally based on Cyclomatic Complexity determined using CodePro, but most classes were above a reasonable threshold. Upon further investigation and through the advice of our superior(s), we decided that the approach did not narrow the scope within manageable limits. 

As a follow-up, we utilized JDepend in order to narrow down the packages by Afferent Coupling. All of the results that were above a tentative threshold of 15 were within the common package, so we focused primarily on that and its sub-packages.

To begin, we ran SpotBugs and CheckStyle on the packages and proceeded to correct important errors (Scary/Scariest bugs in SpotBugs, and essentially nothing in CheckStyle was worth fixing). Next, we generated a large number of test cases for common and its sub-packages using CodePro, and corrected/adjusted them to match our intentions. SonarLint was also used to accompany these other tools, providing key feedback during our test-creation and bug-smashing phase.

We attempted to use CodePro to generate tests for the chosen scope, but found it created too many issues for us to handle; Collin tried. Following that, we began work on our new feature, and related tests.

5.1 Component Testing 

Please visit our commit log for details.
https://github.com/wpetty1/FreeCol/commits/master
 
5.2 Integration Testing 

Due to monetary and time constraints, we have not prepared additional test plans; However, this program should likely be tested to confirm it runs with at least the following configurations (formed using the ACTS Combinatorial Testing Application):

Operating System, Graphics Card, Central Processing Unit
1	Mac OS,	NVidia,	Intel
2	Windows OS,	NVidia,	AMD
3	Mac OS,	AMD	AMD
4	Windows OS,	AMD,	Intel
5	Mac OS,	Integrated Graphics,	AMD
6	Windows OS,	Integrated Graphics,	Intel

5.3 Interface Testing 

This step was skipped for expediency
	
5.4 Security Testing

This step was skipped for expediency

5.5 Performance Testing

This step was skipped for expediency

5.6 Regression Testing

We ran all of the original tests on the original code to make sure there weren't known bugs caught be the tests; All tests passed. We later ran all of the original tests on our adjusted code after multiple corrections, and confirmed that they all still passed.

5.7 Acceptance Testing

This step was skipped for expediency

5.8 Beta Testing

FreeCol is arguably in a beta/post-release testing phase, since the game is available to download from their website. The results of public complaints are included in their issue tracker, on their official github page. We have not intentionally managed to solve any of the open issues.
		
----------------------------------


6.  PASS / FAIL CRITERIA

Please visit our commit log for details.
https://github.com/wpetty1/FreeCol/commits/master

6.1 Suspension Criteria

This step was skipped for expediency

6.2 Resumption Criteria

This step was skipped for expediency

6.3 Approval Criteria

If all of the tests pass when ran, the common package should (hopefully) be fine.
If any of the tests fail, then there are issues that need to be addressed.

----------------------------------

7. TESTING PROCESS

We generated unit tests for the common package and its sub-packages based on our chosen scope. 

7.1 Test Deliverables

All old tests pass on the original program.
All old tests pass on the refactored program.
New tests generated by CodePro were supposed to work, but generally do not run through to completion for reasons we have not addressed.

7.2 Testing Tasks

In order to run the old tests, it seems that we must copy the tests/src folder and all of its contents over to the src folder in the project's base directory. Following that, they're runnable as JUnit Tests.

CodePro's tests are runnable from their own separate project, but are numerous, incomplete, and generally broken.

7.3 Responsibilities

Collin: Using JDepend to find a second approach, Fixing the non-empty generated CodePro tests, SonarLint refactoring.
Cole: Figuring out how to run the original test files, integrating Collin's changes, adding a new feature, maintaining software and GitHub, keeping the group's goals in sight, and reminding them what is needed.
William: Using SpotBugs, PMD, CheckStyle to improve the current program.
Dalton: Using CodePro to narrow the scope (scrapped approach), utilizing the data gathered by Collin's JDepend use to reach the chosen scope, maintaining the Software Test Plan, keeping the group's goals in sight, and general Java/GitHub assistance.

Many of the above responsibilities, particularly bug fixes and the added feature, were a group effort.

7.4 Resources

This step was skipped for expediency

7.5 Schedule

This step was skipped for expediency

----------------------------------

8. ENVIRONMENTAL REQUIREMENTS

This step was skipped for expediency; All requirements are met in some capacity by Towson University.

8.1 Hardware

This step was skipped for expediency; Assume same requirements as FreeCol

8.2 Software

This step was skipped for expediency; Assume same requirements as FreeCol

8.3 Security

This step was skipped for expediency; As an open source project, testing security seems unimportant.

8.4 Tools

* Eclipse IDE
* CodePro - Its analysis function was originally used to create our first scope. This approach was scrapped. The plugin was later used to generate some test cases for our chosen scope.
* CheckStyle - Results Deemed Useless
* SpotBugs - We corrected the bugs found with this within our chosen scope.
* JUnit - Utilized for unit testing.
* Sonarlint - Used to refactor numerous files.
* JDepend - Used to find the packages with highest Afferent Coupling
* ECLEmma - Used to confirm test code coverage.
* ACTS - Used to form combinatorial test groups based on general hardware and software requirements likely expected of FreeCol.

Alternative suggestions that were not fully integrated due to complications and time constraints: 
* Eclipse Memory Analyzer - Doesn't work, due to the build step required to run a program.
* PMD - Doesn't work, seems too complicated and/or useless.
* Google WindowTester Pro - Would be useful for confirming our feature.

8.5 Risks and Assumptions

The primary constraint we have wrestled with: As we have not been solely focused on testing this product, and we have not been previously acquainted with its particular mechanisms, it took longer than desired to familiarize ourselves with the product adequately enough to begin work.

----------------------------------

9. CHANGE MANAGEMENT PROCEDURES

If the testing team does not contest a change, it stays; We trust eachother to not ruin this document, and any extra documentation the others add will be of general benefit.