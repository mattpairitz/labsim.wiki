# Sprint 2 Report #
Presented by Matt Pairitz, Kaye Suarez, Jacob Zelasko

## Introduction ##
The following document outlines the progress of our team’s application, LabSim, for Sprint 2.  We will discuss the various new implementations, new problems encountered and the trajectory for Sprint 3.

## Intended Progress ##
The intended progress for Sprint 2 was to improve and expand the functionality of the components created within Sprint 1.  The specific areas of improvement dealt with the layout of the UI, input validations, background calculations and the molecule representation.

### UI Layout ###
We decided to combine both the beaker view and equation view because of the smaller scale functionality of both.  This layout will continue to improve with the addition of molecules above the equation, since it will correspond to the molecules displayed in the animation section.

### Input Validation ###
We implemented input validation in this sprint. That is, constraints that are required to be within in order for the buffer solution to be valid. The constraints that our sponsor gave us are that neither the acid nor the base can be 0, and they must be within 10 times each other. For example, a buffer solution with 25 mL of acid and 200 mL of base is fine, but a buffer solution with 300 mL acid and 20 mL base is invalid because 20 * 10 < 300. The confirm button will be disabled until the two volume variables are properly within the constraints.

### Graphics ###
For Sprint 2, there was a large amount of reconfiguration of the molecule view.  The first task was to create a react-three canvas versus a static 2D element to expand the functionality of the molecules.  Once created, the logic for drawing each buffer scene needed to be rearranged.  In broad terms, this code calculates random locations for each of the molecules within the scene and displays them.  Basic animation was also added to the molecules.  Currently, they all rotate around a global z-axis point.  

Another addition to the graphics was a pH display on the beaker canvas.  It consists of a line and a rectangle shape as well as displaying a text value corresponding the solutions current pH level.  The pH value is calculated based on the user input and provided chemical calculations and then display within this graphic.


## Progress Reflection ##
Some general reflections regarding Sprint 2 would be the productivity of our team as well as the robustness of the features being implemented. 

### Team Productivity ###
Similarly to Sprint 1, our team had a slow start with this set of implementations.  Being the middle of the semester, we were managing other work loads, which greatly affected our productivity.  Another area that was hindering our progress during this sprint was our communication.  We did not keep contact between our meetings about our various tasks and the activity on GitHub also decreased.  Seeing this issue, we came together to assess the status of our application as well as clearly define our individual tasks.  This shift improved the effectiveness and dynamic of our team.

### Application Accomplishments ###
**react-three-renderer** A major addition was the moving molecules, which required a lot of researching and experimenting.  Many of the techniques that are available in this area utilize advanced Javascript syntax and functionality and with each iteration through the code it becomes easier to understand.  However, the process is time consuming as well as being able to adapt these ideas to the specific needs of our application.

**setState()** This specific functionality will be mentioned in the Problems Encountered section, but a significant of research was done to learn and understand the concept of React object states.  As we continue to develop the application, more research will be done to more fully grasp interactions between React components. 

## Problems Encountered ##
### UI Layout ###
One issue with the current UI is way the elements are being hidden, which is through calls to the DOM.  This is considered bad practice in React.  It affects the efficiency and does not utilize the compartmentalization built into React.  With our continual exposure to React, this problem can be addressed and create more efficient code.

### Input Validation ###
There is a rather serious bug right now with the way the button disables and the warnings display. In React, calls to setState() (the method that updates the properties of a component) are asynchronous, and React will try to batch calls to the method in order to increase performance. Unfortunately, this means that the constraint functions may access state information that hasn’t updated yet, which is exactly what is happening with our confirm button (it will usually end up being logically one state behind). This is obviously a glaring issue, since you can very easily end up in a situation where you can select a buffer outside of the constraints if you mess with the sliders in the right way. This bug (which also still exists in the buffer selection checkbox logic) will absolutely need to be fixed at the very start of Sprint 3. 

### Graphics ###
Various issues were encountered when configuring the logic of the molecule representations.  The molecules needed to be drawn using react-three syntax and components, which causes the code to become more bloated and more complicated to build each object.  The time and effort required to implement the various features of the molecules also increases with this complexity.  

A setback for this Sprint was implementing the strong acid and base molecules.  Because of the specific syntax needed, there were some complications connecting the input from users to the code needed to draw the scene.  This issue needed slightly more effort than originally planned.  The code works on a static level but not dynamic.

Another problem encountered was creating multiple instances of the same object.  This feature proved to be more complicated than originally anticipated because each new instance must hold the object’s shape and randomized position vector in three dimensional space.  This is an important feature that will be necessary for animating realistic collision of the molecules.  With further investigation and code reconfiguration, accomplishing this task will be easier so the team decided to push this issue to Sprint 3.

## Projected Progress ##
The projection of LabSim within the third Sprint will be focused on various UI updates, molecular animations, and testing.

### UI Updates ###
The next step for input validation will be address some bugs and ensuring only valid buffer can be created by a user.  We will also be incorporating pH levels and chemical equations and information, as well as molecule representations within the beaker/equation view to increase usability.

### Molecule Animations ###
More updates to the molecule animation will be made for Sprint 3.  First, we will address adding the strong acid and base molecules to each buffer scene.  After this, the task will be to make a few visual changes.  After speaking with the client, some of the configurations that they outlined were incorrect and will need to be addressed.  The next step will be adding interactions between the molecules that represent the movement of molecules within the corresponding solution.  The final step would be small changes to the layout to be more appealing and user friendly. 

## Burndown Chart ##
The following figure is the Burndown Chart for Sprint 2.  It seems to follow a similar pattern as Sprint 1 with an uneven distribution of closed issues. Our slow start was a combination of the problems discussed in earlier sections with planning, productivity and researching.  One issue was moved from Sprint 2 to 3, which was handling the insertions of strong acid and base molecules into the buffer scene.  

[[images/Sprint2_Chart.png]]

## Group and Project Status ##
For Sprint 2, our team had some setbacks.  There were some issues with our communication and planning of Sprint 2, which caused a loss of steady productivity.  Once this was addressed, we were able to make significant strides with the application.  These implementations include: UI updates, user input constraints and basic molecule animation.  These features will be improved within Sprint 3 to create an increased user friendly environment and more specific to the client’s expectations.