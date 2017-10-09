# Sprint 1 Report #
### Prepared by Matt Pairitz, Kaye Suarez, Jacob Zelasko ###
## Introduction ##
For our CIS 467 capstone project at Grand Valley State University, Team LabSim was tasked in creating a web application that simulates chemical buffer solutions.  The application centers around displaying and calculating chemical formulas and quantities and visuals. The intended users for the program will be chemistry students needing additional resources and exposure for buffer solutions.  The goal of the application is to become integrated into chemistry class assignments to assist in student learning.  Our web application is built using React and the division of tasks was split with Matt setting up the initial development environment and handling a large portion of the data management, the visuals and graphical components were created by Kaye and Jacob handled some visual and input components.  

The following report describes the intended progress, progress reflection, problems encountered in Sprint 1 and our projection for Team LabSim in Sprint 2.

## Intended Progress ##
Our overall intended progress for Sprint 1 was to set up the environment as well as create visual components of the application.   The visual components were intended to have the basic functionality of responding to user input changes.  These functional components grab user input and display various visual representations based on these values.

Some of the specific tasks that we wanted to complete by the end of this Sprint include: a selection list of acid and base pairs for the buffer solutions, ability to incrementally change the volume of available solutions, develop basic graphical components of initial view (beaker, solution and molecules), dynamic visual representations based off of user input (solution volume and type of molecules), basic display of numerical outputs and ability to reset application to beginning state. 

### Functional Input Components ###
The functional input components include a checkbox for selecting a buffer solution and various sliders for selecting volume levels.  It also includes the selection of an acid or base with a corresponding volume slider as well. 

**Buffer Checkbox**
The user can select a buffer from the radio options and the changes will show up back on the lab bench.

**Buffer Sliders**
Slider bar for selecting volume of solution. There is also an input box so the number can be typed too.

**Strong Acid / Base Checkbox and Slider**
Radio button selection and slider volume control for the strong acid/base. This will also have an option to be disabled if 'None' is selected.

### Reactionary Components ###
The reactionary components are the portions of the screen that grab the user input and change it accordingly.  They display value updates of the various buffer sliders, the graph view, the equation and the graphics.

**Input Value Display**

Shows the current value of the volume slider. We are still working on being able to type the number in through that box because of string and num type conversions. 

**Graph View**

When something on the selection menu changes, we want the graph to be updated appropriately. The graph takes input from the volume and selection menus. On change, the graph will be re-drawn. There are a number of improvements we can still implement for this view to make it sleeker. 

**Equation View**

The equation view is simply a text div whose contents change based on the state of the buffer checkbox. There are four possible equations. The equations are as follows:

Buffer equations:

Buffer 1 (0.1 M HA + 0.1 M NaA*):		HA + H2O ⇌ H3O+ + A

Buffer 2: (0.1 M HF + 0.1 M NaF*):		HF + H2O ⇌ H3O+ + F

Buffer 3: (0.1 M HClO + 0.1 M NaClO*):		HClO + H2O ⇌ H3O+ + ClO

Buffer 4: (0.1 M NH4Cl + 0.10 M NH3**):		NH3 + H2O ⇌ OH + NH4+

**Graphics**

The first portion of the graphics in Sprint 1 consist of a beaker and solution built from a static 2D rectangle and a dynamic filled rectangle area.  The beaker is a fixed size that does not move or change within the application.  However, the solution captures the slider values and converts the mL input into a change in pixels that adjusts the displayed height.

The second portion of the graphics is the construction of the molecules.  The creation of each molecule is individual and then combined when creating various configurations from the user inputs.  Each molecule is drawn by calling the corresponding function that sets the correct size, shape, color and charge.  The compounds are drawn by a combination of molecule functions to form the correct shape configurations. Ex: Drawing NH4Cl would draw 1 N molecule, 4 H molecules at 90° and 1 Cl molecule.

[[images/Molecule_ShapeColor_cropped.png]]

_Figure 1: Individual Molecule Shapes and Color_

[[images/Sprint1Molecules.png]]

_Figure 2: Example of Molecule Configurations_

## Progress Reflection ##
For Sprint 1, we were able to complete most of our intended tasks and features.  In broad terms, the application displays the various views by capturing the user inputs and processing them. The division of the work seemed to assist our ability to complete our tasks because we were able to offer our various expertise and experience with certain portions of the application.  Some of the initial lessons that were learned were setting up the development environment for React.  Two of our team members had no prior exposure to React before this project, so most of the beginning steps for them were familiarizing themselves with its basic functionality and integrations.  If any problems occurred, our other team member was available to assist and help sort out any issues. 

As a team, we have also been able to avoid individual work flow issues and conflicts.  When creating or updating various portions of the application, we are careful to not disrupt any of the previous and functioning code.  By using separate branches that correspond to various application views, we are able to reduce these possible conflicts.

Other major realizations that occurred within Sprint 1 was the amount, format and specific information needed from our sponsor as well as the construction of some of the views.  As we would make progress with various parts of the application, it became clear that most of our information, user interaction, outputs had to be provided by our sponsor.  We had to begin prompting questions, such as “what are the maximum and minimum volumes of all the solutions?”, “what are the various shapes and colors of molecules?” and “which molecules need to be displayed when?”.  At times, the process of transferring chemistry logic into computer code was quite overwhelming.  In this Sprint, we needed to handle a few specific restraints, but for the next sprint there will be a larger portion of the application that needs to handle a significant amount of specific chemical calculations.  These calculations will play a large part in the next iterations and updates to the various data displays.

## Problems Encountered ##
During Sprint 1, we encountered some setbacks and problems.  Some were environmental as well as situational. 

### Initial Discoveries ###
An initial issue was setting up the React environment and learning the basics and functionality of React.  Two of our group members have not had much exposure to programming with React, so much of the beginning work was spent researching and learning new skills.  Another initial issue we had encountered is the large demand of chemistry knowledge.   In order to create various parts of the application, it requires a certain level of understanding to form detailed and prompted questions to our sponsor to successfully bridge the gap of chemistry and code.  This can be time consuming because it requires certain degree of work and dependence on our sponsor. 

### Component Creation and Functionality ###

**Graph**

The graph is straight forward but needs a little more looking into for full functionality. The graph updates according to changes in the selection menu but we still need to add the strong acid/base but that is just like the other two already done. We may also experiment with other libraries: D3plus has worked well with React but there is a message that obscures the graph every time the graph redraws. 

**Beaker and Solution**

Another issue encountered was updating the solution value of the beaker graphics.  The solution simply captures the slider values and adjusts the size of the graphic.  The complication came when there needed to be a way to convert a numerical mL value into a visual pixel change that dynamically changed with the input.  The issue was finally resolved by clearing the canvas each time the shapes were drawn.

**Drawing Molecules**

Drawing the various molecules also posed various complications.  The first complication arose with finding a way to capture the individual molecules that needed to be displayed based on buffer selections.  The second complication arose when various configurations needed to be constructed as well as corresponding charges.  Currently, the molecules are drawn onto the screen statically, so they have both preset quantity and value.  This is not an ideal way of producing the display, but the first step that needed to be addressed was to create the various molecules. 

## Projected Progress ##
The intended progress of Sprint 2 for our application will be heavily focused on increasing the functionality of each of the display components.  In addition to the added functionality, Sprint 2 will be mathematically focused.

Some of the predefined features of Sprint 2 are to clearly divide the output views of the application (beaker/solution view, graph view, molecular view, equation view), display proper calculations for the graph data, output a more realistic display of the ratio of molecules, a basic animation of molecules and the ability to toggle the different views on and off. 

Sprint 2 will implement the various provided background chemistry calculations that need to occur in order to display outputs, such as pH and ratio of molecules.  These calculations will be used to display the data for the graph as well as provide a distribution value of molecules in each of the solutions.  The molecule graphics will be displayed in a higher quantity and also transitioned from static to simple dynamic visuals.  The equation displayed will also display molecules above the corresponding symbol.  Sprint 2 will also establish a progression of steps for the users as views will be toggled on / off based on selections.

As we near the end of sprint 2 we hope to be on track to begin user testing. If the app looks good enough that we feel we could get good feedback, we have been discussing with the professor about candidates for people to work their way through a lab like a student might and give us feedback. In addition to user testing, we will start adding a test suite in too to make sure our configuration and any changes we make don't break the current build.

Sprint 2 will focus on improving the application now that we have our foundation laid. We would hope to have a testable app as we near the end so that sprint 3 can be mostly polish for the view and continued user testing.

### Graph ###
In order to improve the graph we may experiment with a new library. Having a message pop-up with every re-draw is not pleasing to the eyes. Also we need to make sure that in the case of an error, such as a user typing not a number into the input box, doesn't propagate back to the graph and break it. 

### Equation ###
The next step for the equation view is to include the strong acid and base reactions based on the state of both the buffer and strong checkboxes. When ‘None’ is selected, Those equations are as follows:

Add acid equations:

Buffer 1:	H+ + A ⇌ HA

Buffer 2:	H+ + F ⇌ HF

Buffer 3:	H+ + ClO ⇌ HClO

Buffer 4:	H+ + NH3 ⇌ NH4+

Add base equations:

Buffer 1:	OH + HA ⇌ H2O + A
 
Buffer 2:	OH + HF ⇌ H2O + F

Buffer 3:	OH + HClO ⇌ H2O + ClO

Buffer 4:	OH + NH4+ ⇌ H2O + NH3

In addition, the equation will be reformatted and improved to create a better user experience.

### Molecules ###
Currently, the molecules are statically drawn onto the screen and only when input values change do they change.  The intention for Sprint 2 for improving the molecules is to utilize the same layout and logic but use a more robust graphic rendering technique.  Because of some complications with an initial integration between React libraries, the graphics are not being drawn in the most efficient and logical way for the needed upcoming features.  Because of the effort needed to draw all the various molecules and configurations posed many variables, our main team member working on the graphics decided to use a much simpler technique to display them, but establish the groundwork to improve them for future sprint releases.  This will be done using the integration of react-three and react-three-renderer.  These libraries will allow more dynamic abilities to the molecules, such as position and quantity.

## Burndown Chart ##
The following figure is a burndown chart for our Sprint 1.  When reviewing the chart, it is clear that our team had a slow start to development based on reasons previously mentioned.  The overall use of the pipelines and issues with the backlog was a process we were not immediately comfortable with either.  We probably should have included issues regarding the various research and outside tasks that we needed to accomplish before certain parts of the code could be written.  This is something that we would also like to focus on in Sprint 2.

[[images/Sprint1_Burndown.png]]

_Figure 3: Sprint 1 Burndown Chart_

For our issues, we had a number of larger features as individual issues and an epic for the two parts of the graphics.  In the future, it would be beneficial to separate features to even more simplistic terms, so that effort can be more easily estimated as well as increase the accuracy of our reports at the end of each sprint. 

With some of our miscalculations of efforts at the end of Sprint 1, we were unable to complete three issues.  One of the miscalculations was with the amount of effort needed to create and display the various graphics as well as the attempt to integrate chemistry calculations this early in development.  These unforeseen complications caused three issues to be moved to Sprint 2.

Issues Moved to Sprint 2:

#9: Unformatted numerical outputs from user inputs (pH, equations).

#10: Application reset option.

#12: Transfer data from spreadsheet to json files.

## Conclusion: Group and Project Status ##
Overall, our team is pleased with the progress and tasks accomplished within Sprint 1.  There was an initial slow start to production because there was a lot of groundwork that needed to be covered and established.  There were development environment setbacks and a need for outside research as well as various pieces of information required from our sponsor.  Once these issues were more clear and resolved, the speed of our development and completion of features was able to improve.  For the next sprint, we will be improving user input capture logic in order to easily apply mathematical calculations as well update displays using these outputs.  Sprint 2 will be more focused on the background chemistry controlling data outputs versus Sprint 1, which focused on the layout and functionality of major components in the application.