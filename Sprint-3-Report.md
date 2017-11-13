# Sprint 3 Report #
Presented by Matt Pairitz, Kaye Suarez and Jacob Zelasko

## Introduction ##
The following document outlines the progress of our team’s application, LabSim, for Sprint 3.  In this report, we will discuss new implementations and updates, new problems encountered and the trajectory for the final weeks of production.

## Intended Progress ##
The intended progress of the Sprint 3 was to improve and update various features of the application.  The focused features were the UI layout, mathematical calculations, 2D and 3D molecules.

### UI Layout ###
Several improvements were made within this sprint to provide the UI with a stable input validation, navigation through selections, and visual aesthetic.

A primary task for this sprint was to fix small inconsistencies associated with the input validation based on the provided constraints. This inconsistency of accepting invalid inputs has been eliminated and provides the accurate data for simulation.  Another adjustment made was making the numbers within the input boxes below the slider bars read-only, which would ensure no invalid values can be entered.

To achieve better user navigation, a back button was added to switch between the buffer selection panel and acid/base selection panel. There were multiple techniques that could be used to achieve this functionality and our team decided on utilizing a common and simple solution of showing and hiding the components.

Minor adjustments were made to the look and design of the elements within the application.  Some stylistic differences were made to the various button and slider components as well as the layout of the various sections within the application.  These changes helped improve the design of the application.
### Mathematical Calculations ###
With all of the components in a workable state, our next goal was to get the data correct. This sprint was spent interpreting the documents given to describe the formulas and when to use them. The numbers and their intermediate steps are displayed so that us and our testers can pinpoint problems.

### 2D / 3D Molecules ###
Some updates and changes were made to drawing 2D and 3D molecules.  These updates included: reusing previous code for 2D graphic display of molecules, adding and animating acid and base molecules to the scene and fixing 3D molecule configuration.

**2D Molecules**

One requirement for the application was to display the molecules of the buffer solution and reactions in conjunction with the corresponding equations.  This was achieved by reusing previous code written in the early stages of molecule creation by drawing static 2D graphics on a canvas.  There are two canvases that are drawn in the equation component with one displaying the selected buffer and the other displaying the acid or base reaction depending on the buffer.  Figure 1 displays an example of a selected buffer and base with the corresponding molecules.  Small changes were made to position the molecules, correct the charges and refactor the code for this functionality.

[[images/2DMolecules.png]]

_Figure 1: 2D Molecule Canvas_

**3D Molecules**

The first task for updating the 3D graphics was to be able to add the acid and base molecules into each of the buffer scenes depending on the user input.  The next step was to animate them using the same basic technique as the molecules in the buffer solutions.  After this was accomplished, we realized there were several changes that needed to be made to the buffer, acid and base molecule configurations.  Originally, they were separated, but actually needed to be grouped together to show an accurate representation.

## Progress Reflection ##
After the previous Sprint, our team has made several improvements that assisted in the productivity of our team. This allowed for more updates to be made as well as as a more effective use of the shorter time frame of Sprint 3. 

### Team Productivity ###
As a whole, were more clear with establishing tasks and tracking these tasks.  We also divided our issues into smaller ones so our progress would show a more accurate display of completed tasks.  Overall, this is noticeable difference when looking at the burndown chart.

### Application Accomplishments ###
Some notable accomplishments for Sprint 3 were the background calculations that are essential to the learning objective of LabSim. 

*Chemistry*

## Problems Encountered ##
For Sprint 3, some problems encountered were within the mathematical and animation portion of the application. 

### Chemistry Mathematics ###
The two documents provided for the math were different. One was an excel spreadsheet and the other was a typed pdf of equations. The excel spreadsheet, as we came to learn, used an approximation method that was different than the typed equation and the notation for variables slightly different. Although it is no longer a problem it highlighted a certain type of obstacle that stems from working with a group of clients. By understanding the issue at hand, the resolution was easy with help from the professor.


### Molecule Animations ###
Some issues were encountered with the molecule animations, such as adding multiple instances of an object.  This  feature has and will require more effort than initially intended.  In addition, our sponsor and team were discussing molecule animations and the desired feature would include several behaviors of multiple molecules within each buffer.  We reached a compromise after discussing an effective way that would meet the need of the application, but also stayed in the scope of the project.  We decided to work on isolating only one set of reacting molecules that would interact, which would decrease functionality but is more of a reasonable implementation for the current status of the project. 

## Projected Progress ##
The projected progress of the application upon the final weeks of production will be more improvements to user experience and making sure it meets the sponsor’s requirements.

### UI Layout ###
With the final weeks of production, the UI will continue to be modified based on feedback from our sponsor and other users.  Some of these changes will include the display of the calculated data and the connection between the various views of the application, for example, the beaker and molecule graphics.

### Data Displays ###
One minor fix to the data displays was to choose a library other than D3.js so there is no re-rendering message. This has been moved to Sprint 4 because there were other more pressing issues and for this early testing phase, D3.js will work well.

### Molecule Animations ###
The projected progress of the molecule animations is to isolate the molecules involved in the reaction and display the interaction between them.  We will focus on the first buffer solution because it acts as a base case and then if possible will use the same technique with the other buffers.  The other feature that we would like to implement is multiple instances of same molecules based on volume.

## Burndown Chart ##
The burndown Chart for Sprint 3 shows displays the listed improvements with our teams productivity.  Unlike previous sprints, our team was able to accomplish tasks in the early stages as well as relatively consistently throughout the sprint.  One issue was again moved to the final production of the application, which is adding multiple instances of the molecules on the canvas.  Based on some discussions and necessary reconfigurations with our sponsor, it made more sense to keep this issue in the backlog. 

[[images/Sprint3_Chart.png]]

_Figure 2: Sprint 3 Burndown_

## Project & Group Status ##
Overall, our team was more productive and effective at accomplishing the tasks of Sprint 3.  We made drastic improvements to our team management that were visible on our burndown chart.  These will be carried over into our next weeks of production to produce the final application.