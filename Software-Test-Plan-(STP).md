## Group 2WC (To The Western Sea)

* **Collin** Peluso
* Dalton **Watts**
* **Cole** Bennington
* **William** Petty

![](http://www.freecol.org/templates/freecol/images/logo.png)

FreeCol

Software Quality Assurance Plan

Version: (3)	Date: (05/15/2018)
 

Document History and Distribution



1. Revision History

* Revision #	Revision Date	Description of Change	Author
* 1		4/16/18         Ran analysis (CodePro)  Collin
* 2		4/30/18         Ran analysis (Jdepend)  Dalton
* 3		5/15/18		Wrapping up		Dalton			
			
			
			
			
 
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

Please see 2 for specific testing information. 

The primary constraint we have wrestled with: As we have not been solely focused on testing this product, and we have not been previously acquainted with its particular mechanisms, it took longer than desired to familiarize ourselves with the product adequately enough to begin work.

1.3 Scope 

We will be using Github for version control, and updating the Software Test Plan as we make further decisions about our approach. 

1.4? 1.5? Definitions and Acronyms 

Cyclomatic Complexity: The number of linearly independent paths in the program's source code. 
Afferent Coupling: The number of classes in other packages that depend upon classes within the package.

----------------------------------

2. TEST ITEMS

TBD

2.1 Program Modules 

TBD (Outline testing to be performed by the developer for each module being built.) 
		
2.2 User Procedures 

N/A: While we understand that automating tests for user documentation would be useful, it did not fit into our schedule.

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

We also will not be testing any classes outside of the common package, as a result of our chosen scope.
		
----------------------------------

5.  APPROACH

Our original approach to testing was originally based on Cyclomatic Complexity determined using CodePro, but most classes were above a reasonable threshold. Upon further investigation and through the advice of our superior(s), we decided that the approach did not narrow the scope within manageable limits. 

As a follow-up, we utilized JDepend in order to narrow down the packages by Afferent Coupling. All of the results that were above a tentative threshold of 15 were within the common package, so we focused primarily on that and its sub-packages.

To begin, we ran SpotBugs and CheckStyle on the packages and proceeded to correct important errors (Scary/Scariest bugs in SpotBugs, and essentially nothing in CheckStyle was worth fixing). Next, we generated a large number of test cases for common and its sub-packages using CodePro, and corrected/adjusted them to match our intentions. SonarLint was also used to accompany these other tools, providing key feedback during our test-creation and bug-smashing phase.

5.1 Component Testing 

TBD (Testing conducted to verify the implementation of the design for one software element (e.g., unit, module) or a collection of software elements. Sometimes called unit testing. The purpose of component testing is to ensure that the program logic is complete and correct and ensuring that the component works as designed.)
 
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

If we fail to make 'em work:
We recognize that there are a number of test cases provided by the developers, but we have been unable to run them.

Otherwise:
TBD (Can we get these to work? They're there, but I can't run them for some reason. Write here about their results.)

5.7 Acceptance Testing

This step was skipped for expediency

5.8 Beta Testing

FreeCol is arguably in a beta/post-release testing phase, since the game is available to download from their website. The results of public complaints are included in their issue tracker, on their official github page. We have not intentionally managed to solve any of the open issues.
		
----------------------------------


6.  PASS / FAIL CRITERIA

TBD (Specify the criteria to be used to determine whether each item has passed or failed testing.)

6.1 Suspension Criteria

TBD (Specify the criteria used to suspend all or a portion of the testing activity on test items associated with the plan.)

6.2 Resumption Criteria

TBD (Specify the conditions that need to be met to resume testing activities after suspension. Specify the test items that must be repeated when testing is resumed.)

6.3 Approval Criteria

TBD (Specify the conditions that need to be met to approve test results. Define the formal testing approval process.)

----------------------------------

7. TESTING PROCESS

TBD (Identify the methods and criteria used in performing test activities. Define the specific methods and procedures for each type of test. Define the detailed criteria for evaluating test results.) 

7.1 Test Deliverables

TBD (Identify the deliverable documents from the test process. Test input and output data should be identified as deliverables. Testing report logs, test incident reports, test summary reports, and metrics' reports must be considered testing deliverables.)

7.2 Testing Tasks

TBD (Identify the set of tasks necessary to prepare for and perform testing activities. Identify all intertask dependencies and any specific skills required.)

7.3 Responsibilities

TBD (Identify the groups responsible for managing, designing, preparing, executing, witnessing, checking, and resolving test activities. These groups may include the developers, testers, operations staff, technical support staff, data administration staff, and the user staff.)

7.4 Resources

TBD (Identify the resources allocated for the performance of testing tasks. Identify the organizational elements or individuals responsible for performing testing activities. Assign specific responsibilities. Specify resources by category. If automated tools are to be used in testing, specify the source of the tools, availability, and the usage requirements.)

7.5 Schedule

TBD (Identify the high level schedule for each testing task. Establish specific milestones for initiating and completing each type of test activity, for the development of a comprehensive plan, for the receipt of each test input, and for the delivery of test output. Estimate the time required to do each test activity.)
(When planning and scheduling testing activities, it must be recognized that the testing process is iterative based on the testing task dependencies.)

----------------------------------

8. ENVIRONMENTAL REQUIREMENTS

TBD 	(Specify both the necessary and desired properties of the test environment including the physical characteristics, communications, mode of usage, and testing supplies. Also provide the levels of security required to perform test activities. Identify special test tools needed and other testing needs (space, machine time, and stationary supplies. Identify the source of all needs that is not currently available to the test group.) 

8.1 Hardware

TBD (Identify the computer hardware and network requirements needed to complete test activities.)

8.2 Software

TBD (Identify the software requirements needed to complete testing activities.)

8.3 Security

TBD (Identify the testing environment security and asset protection requirements.)

8.4 Tools

TBD (Identify the special software tools, techniques, and methodologies employed in the testing efforts. The purpose and use of each tool shall be described. Plans for the acquisition, training, support, and qualification for each tool or technique.)

8.5 Risks and Assumptions

TBD (Identify significant constraints on testing such as test item availability, test resource availability, and time constraints. Identify the risks and assumptions associated with testing tasks including schedule, resources, approach and documentation. Specify a contingency plan for each risk factor.)

----------------------------------

9. CHANGE MANAGEMENT PROCEDURES

TBD (Identify the software test plan change management process. Define the change initiation, change review, and change authorization process.) 


SpotBugs Fixes:

Suspicious comparison of Integer references in net.sf.freecol.common.model.Limit.evaluate(Integer, Integer)[Scariest(1), High confidence] 
//case EQ: return lhs == rhs;
//integer comparison, change to .equals

Suspicious comparison of Integer references in net.sf.freecol.common.option.RangeOption.getValueRank()[Scariest(1), High confidence]
//if (i == getValue()) return rank;
//integer comparison, change to .equals

Suspicious comparison of Integer references in net.sf.freecol.common.option.SelectOption.setValue(Integer)[Scariest(1), High confidence]
//if (i == value) { // Found a valid selection
//integer comparison, change to .equals

Incorrect lazy initialization and update of static field net.sf.freecol.common.io.FreeColDirectories.autosaveDirectory in net.sf.freecol.common.io.FreeColDirectories.deriveAutosaveDirectory()[Scary(8), Normal confidence]
//