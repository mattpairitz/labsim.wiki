# Team LabSim #
Matt Pairitz, Kaye Suarez and Jacob Zelasko

## Overview ##
The main purpose behind the development of this application is to produce an interactive simulation that assists students in understanding the fundamentals of buffer solutions in chemistry.  The layout of the application mimics a laboratory experience and exercise without needing a lab or lab equipment.  Because it will be a tool for learning, a high priority requirement is the ability to experiment with various inputs and observe the corresponding outputs.  In order to display the outputs, defined background chemical calculations will be performed and then formatted.  In addition, the application will provide users different representations of the same information that simultaneously change as the input values are altered.

## Languages ##
### React.js ###
React will be used to form the child components and parent container for the webapp. React also allows us to let each component have it’s own .js file which will make the process of development less prone to merge conflicts. React is often considered the V in MVC and this is exactly what we will use it for. The parent will hold all of the details that the user can change about the experiment and each child component will be passed options which, when changed, will propagate that change back to the parent for re-rendering. 

### WebGL / three.js ###
WebGl and three.js will be used to handle the web graphics of the application.  WebGL (Web Graphics Library) is a Javascript API for rendering 3D graphics within compatible web browsers without the need for plug-ins.  It is integrated through the use of the web page canvas elements as well as various others. The basic design of WebGL programs is control code written in JavaScript and shader code written is OpenGL Shading Language, which is executed on the GPU.  In order to assist and expedite the use this language, the three.js library will be used to create the 3D graphics.  The features of this library will allow for easier creation of geometric objects and animations.

### D3.js / D3plus.js ###
Both D3.js and D3plus.js will be used to format the data from the chemical calculations. We will use the flexibility provided by both libraries to explore how best to chart the time progression of the chemical reaction. D3plus is simply D3 wrapped with a quite a few commonly used options so which library we use will come down to a matter of preference. We chose D3 because it is open source and well-documented.

[[images/UserInterface.jpg]]
_Figure 1: Design Layout of User Interface_
## Web Application Views and Components ##
### Basic Design ###
The application will consist of four main display components: Beaker/Solution, Graph, Molecule and Equation.  All of these displays will be interconnected based on user inputs and calculations that correspond to the available selections.  Each view can be toggled on/off for users to be able to experience and access all representations of data independently or cohesively.  In addition, the user will also be able to reset the application to experiment with all the available input values. 

### Beaker / Solution View ###
The Beaker/Solution View will be the main display of the web application.  It will consist of the chemistry equipment, such as the beaker and the resulting solution based on input values.  Users will be able to choose between a set four combinations of potential buffer solutions.  After selecting a combination, users will be able to set independent volumes of both components.  This is will then update the graphics of the beaker and solution respectively.  

### Graph View ###
The Graph View of the application will handle chemical calculations and displays that result from the user inputs within the Beaker/Solution View.  It will format data into a readable graphical representation of pH levels and ratios of particles in the solution.  All of these necessary calculations and intended output values will be provided by the GVSU Chemistry Department, but the implementation and creation will be done by our team.

### Molecule View ###
The Molecule View of the application will provide the magnified representation of the chemical interactions within the buffer solutions.  It will consist of graphics to represent the various molecules that compose each of the buffer solutions.  This view will also populate the view with a representation of the particle ratios performed with the Graph View.  The other component of the Molecule View is to provide animated chemical interactions to further the understanding of molecule movement. 

### Equation View ###
The Equation View displays the corresponding chemical equation to the user selected buffer solution.  It will use the symbolic representation of the chemical reactants and products in addition to the graphic shapes used within the Molecule View of the application. 

## Approach to Software Organization ##
### Development ###
We are making this web app as a node project. We have all our dependencies defined in our package.json which makes it easy to pull down the code and initialize the project without having to have all of the node modules stored on github. To facilitate compilation we are using webpack. This helps bundle all of dependencies and components into a small executable.

### Rationale ###
Webpack provides an easy way to create an executable web app. There is also an command line option called --watch which allows for continuous re-compilation and hot-loading the code so changes are viewable on refresh after a save. There are still some optimizations to make to the size of our bundle and redundant dependencies. Using npm was a natural choice because all of the libraries we are using have a version on npm and node plays well with deploying as a web application.

## Sprint Planning ##
### Sprint 1 ###
* Separate the simulation into logical React component views.
* Create a selection list of Acid/Base combinations for building the buffer solutions.
* Ability to incrementally change volume of available solutions.
* Develop basic graphical component of initial view (beaker, solutions, molecules, etc.).
* Produce the proper visual representations based on selections (volume of solution, type of molecules in solution).
* Basic display of numerical outputs (pH, chemical reaction equation).
* Ability to reset application to beginning state.

### Sprint 2 ###
(Subject to change based on progress of Sprint 1.)

* Divide the simulation into multiple interconnected views / components that change simultaneously with inputs (beaker/solution view, graph view, molecular view, equation view).
* Proper calculations will be displayed and formatted within the graph view as inputs change.
* Additions to the molecular view of solutions will display accurate ratios between types of molecules based on concentration. 
* Basic animation and movement of molecules within the molecule view.  
* Ability to toggle all views / components on and off.

### Sprint 3 ###
(Subject to change based on progress of Sprint 2.)
* Integration of descriptions and annotations of various user interactions with application.
* Realistic collision animation of molecular interactions within the various solutions. 
* Deployment of application on web for easy user access.

## Testing ##
For individual components, unit testing will be done before each component being worked on is added to the current prototype to ensure that the component doesn’t break anything else. In addition, for the parts that are a bit more involved chemistry-wise, we plan on using part of our weekly meetings with the client to step through scenarios with them to ensure that everything is correct and accurate.


Due to this application not requiring much in the way of user input, there’s a very limited amount of possible states the application can be in. As such, once all the components come together and things look the way they should, we’ll simply exhaustively test and observe every possible combination of acid/base, volume, different combination of different views and how they look with each other, and so on and so forth. This will ensure that everything is working as intended. 


## Work Environment ##
The development of the application will be done using git.  Both development and production branches will be used for organizing the work flow for each team member.  For local development by each team member, various development branches will be used as new features are in production.  Once completed, the various branches will be merged to a main branch.  This will represent the most up-to-date version of the application.  In instances of collaboration within a development branch, those team members affected will negotiate who and when each can access that specific branch.  Once a final deliverable is produced, the application will be hosted at the desired location of the client.

## Division of Labor ##
With the various front-end expertise of Matt, Jacob and Kaye and the large bulk of front-end components, each will contribute to the collection of elements that compose the application.  Matt will primarily focus on the dev process for the app and using React to feed data from the children to the parent component. Moving forward, he will continue to design the layout of the components and then focus on specifically on the data visualization. Jacob will develop the other components for the user to control the simulation.  This would include acid/base combinations, solution volume, chemical equations and application reset.  Kaye will focus on the creation of the 2D and 3D graphics of the application that form the beaker/solution view and molecule view.  Jacob and Kaye will collaborate on the creation of the realistic animations of the molecules.  All members will contribute towards the proper correlations between the various views and interactions that are interconnected through the user input, chemical calculations and 2D/3D representations.  
