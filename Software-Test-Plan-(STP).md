## Group 2WC (To The Western Sea)

* **Collin** Peluso
* Dalton **Watts**
* **Cole** Bennington
* **William** Petty

![](http://www.freecol.org/templates/freecol/images/logo.png)

FreeCol

Software Quality Assurance Plan

Version: (2)	Date: (04/30/2018)
 

Document History and Distribution



1. Revision History

* Revision #	Revision Date	Description of Change	Author
* 1		4/16/18         Ran analysis (CodePro)  Collin
* 2		4/30/18         Ran analysis (Jdepend)  Dalton
			
			
			
			
			
 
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

TBD `The Introduction section of the Software Test Plan (STP) provides an overview of the project and the product test strategy, a list of testing deliverables, the plan for development and evolution of the STP, reference material, and agency definitions and acronyms used in the STP.`

**The Software Test Plan (STP) is designed to prescribe the scope, approach, resources, and schedule of all testing activities. The plan must identify the items to be tested, the features to be tested, the types of testing to be performed, the personnel responsible for testing, the resources and schedule required to complete testing, and the risks associated with the plan.**

1.1 Objectives  

Overall, we aim to generally improve the quality of FreeCol by focusing on the classes that will do the most to affect the program as a whole. Based on our analysis, we have narrowed it down to a few packages contained in the "common" package.

1.2 Testing Strategy 

TBD

1.3 Scope 

We will be using Github for version control, and updating the Software Test Plan as we make further decisions about our approach. 

**Testing will be performed at several points in the life cycle as the product is constructed. Testing is a very 'dependent' activity. As a result, test planning is a continuing activity performed throughout the system development life cycle. Test plans must be developed for each level of product testing.**

1.5 Definitions and Acronyms 

N/A

----------------------------------

2. TEST ITEMS

TBD

2.1 Program Modules 

TBD (Outline testing to be performed by the developer for each module being built.) 
		
2.2 User Procedures 

TBD (Describe the testing to be performed on all user documentation to ensure that it is correct, complete, and comprehensive.)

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
		
----------------------------------

5.  APPROACH

TBD

5.1 Component Testing 

TBD (Testing conducted to verify the implementation of the design for one software element (e.g., unit, module) or a collection of software elements. Sometimes called unit testing. The purpose of component testing is to ensure that the program logic is complete and correct and ensuring that the component works as designed.)
 
5.2 Integration Testing 

TBD (Testing conducted in which software elements, hardware elements, or both are combined and tested until the entire system has been integrated. The purpose of integration testing is to ensure that design objectives are met and ensures that the software, as a complete entity, complies with operational requirements. Integration testing is also called System Testing.)	 

5.3 Interface Testing 

TBD (Testing done to ensure that the application operates efficiently and effectively outside the application boundary with all interface systems.)
	
5.4 Security Testing

TBD (Testing done to ensure that the application systems control and auditability features of the application are functional.)

5.5 Performance Testing

TBD (Testing done to ensure that that the application performs to customer expectations (response time, availability, portability, and scalability)).

5.6 Regression Testing

TBD (Testing done to ensure that that applied changes to the application have not adversely affected previously tested functionality.)

5.7 Acceptance Testing

TBD (Testing conducted to determine whether or not a system satisfies the acceptance criteria and to enable the customer to determine whether or not to accept the system. Acceptance testing ensures that customer requirements' objectives are met and that all components are correctly included in a customer package.)

5.8 Beta Testing

TBD (Testing, done by the customer, using a pre-release version of the product to verify and validate that the system meets business functional requirements. The purpose of beta testing is to detect application faults, failures, and defects.)
		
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