<h1>QA plan</h1>
**How stabilization will happen?**

*  Each version of the software will have an internal test. 
*  When the prototype is ready we will have one extra internal test and one external test with a minimum of 5 external testers.
*  When the alpha is ready we will have two extra internal tests and two more external tests.[External test](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/wiki/0.9-External-test-feedback-conclusions)
*  We will also have testing between versions.

**How the testing will be implemented?**

Each internal tester is going to have a list of all the features that the game has, and the tester is going to make sure that each of this features work on multiple situations. 
External testers will play the game once without having a list of features to find usability/accessibility problems (also bugs) and a second time with a list of features to find bugs. 

**Testing between versions**

Testing between versions will occur when a new feature is completed (previously verified by the person/s in charge of the task) and it has to be verified. During the verifying process a tester (different from the task maker) will test the feature, if a bug occurs a new issue will be opened and the card will return to in process.

**QA workflows**
*  QA workflow before 0.5 version:
![QA plan before](https://raw.githubusercontent.com/joeyGumer/Pixel_Mirror--Diablo_II/Wiki_Images/Diablo2/Wiki_Images/QA%20plan/QA_Workflow.png)
*  QA workflow after 0.5 version:
![QA workflow after](https://raw.githubusercontent.com/joeyGumer/Pixel_Mirror--Diablo_II/Wiki_Images/Diablo2/Wiki_Images/QA%20plan/QA_WorkflowAfter.png)

<h3>How to make a new repro case:</h3>

**Things that must be in the repro case:**

* Bug Name: Application crash on clicking the SAVE button while creating a new user.
* Class: Major | USE LABEL
* Type: Type of the bug | USE LABEL
* Priority: HIGH (High/Medium/Low) | USE LABEL
* Build Number: Version of the software where the bug appears
* Frequency : How often it can be reproduced.
* Description: Description of the bug
* Steps To Reproduce: Steps to make the bug happen
* Assigned to: View QA workflow
* Status: Use github tool / labels
* Bug ID: Github Assigns automatically
* Reported By: Github does automatically
* Reported On: Github does automatically

_Optional : Additional info: Info that the tester things that is relevant but doesen't fit in any other part of the reprocase_

**BUG CLASS:** 

1. Critical: These bugs are severe errors that prevent continued gameplay or progression.
2. Major: These bugs are general errors that negatively affects gameplay for the user, but do not halt progression.
3. Minor: These bugs are minor errors that do not significantly affect gameplay, and may be difficult for the average consumer to notice or detect.
4. Exploit : These bugs are used for exploit bugs that affect other players and usually hold as much weight as a Critical bug. (Hacks)
5. Legal: These are issues written for potential copyright infringement, usage violation, misrepresentation or risky content.

**BUG TYPES:**

* Crash/Hang
* Gameplay
* Functionality
* Game Controls
* Collision
* A.I.
* Camera
* Graphics	
* Text
* Sound Effects
* Music
* Dialogue
* Network
* Frame Rate
* Consumer Ratings
* Peripherals

**ISSUES STATUS:** 

* If the issue is opened by the tester don’t add label status.
* If the issue is closed because it’s completely fixed just “Mark as: Closed”.
* Else add corresponding label:
 * Assigning Developer: If it’s you’re area of responsibility and you have to assign a developer to fix the problem.
 * Fixed: If you fix the bug.
 * Testing: If the bug its fixed and its being verified.
 * Scheduled: If you have assigned a developer but the developer isn’t working on the bug yet.
 * Fix in progress : If you (the developer) are fixing the bug. You are working on it.
 * In QA: If you find a bug (this label it’s not necessary).
 * Won’t fix: If the bug it’s not going to be fixed. 

**Repro case Sample:**

![ReproCase Sample](https://raw.githubusercontent.com/joeyGumer/Pixel_Mirror--Diablo_II/Wiki_Images/Diablo2/Wiki_Images/QA%20plan/ReproExample.png)