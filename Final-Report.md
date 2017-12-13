# Final Report #
Presented by Matt Pairitz, Kaye Suarez, Jacob Zelasko

## Abstract ##
Many beginning courses of chemistry introduce the concept of buffer solutions to students.  Often times this is a difficult topic for students to grasp and conceptualize. At Grand Valley State University, chemistry professors provide various online resources that attempt to explain the topic. Each resource has a specific and successful element, but none provide all the desired information to benefit to their teaching and the students learning. This LabSim was proposed as a solution to this problem.

The objective of LabSim is to present a web application simulation that assists students in understanding and modeling the fundamentals of buffer solutions. The layout mimics a laboratory experience and allows users to experiment with various selections and observe the change in outputs and displays. The users begin by selecting a buffer identity, setting an amount, confirm the selections and add and set an amount of an acid or base. The results based on these values are then formatted simultaneously into mathematical calculations, a graph, a reaction equation with corresponding molecules and an animated molecule display.

The application was built using React.js and other javascript libraries to assist in producing the various views.  The elements of the application followed specified conditions based on user input outlined by the intended purpose of the simulation.  Some of this information included: buffer identities, reaction equations, pH calculations and molecular configurations. 

## Introduction ##
Interactive Simulations for Chemistry Learning: Modeling Buffer Solutions (LabSim) is a web application that intends to assist student learning by creating visuals of buffer solutions.  The first step of the simulation is to select one of four available buffer identities: HA / A-, HF / F-, HClO / ClO-, NH4+ / NH3 .  After selecting the buffer, the volume of each part can be selected from 1mL to 1000mL.  With the buffer and amount selected and the constraints of the input are met, the user can advance to select either a strong acid (HCl) or strong base (NaOH) into the solution from 1mL to 200mL.  

With the various changes of inputs, the displays on the screen are updated.  The beaker on the screen displays the volume and pH of the current solution.  The equations and 2D molecule visuals are updated based on the combination of buffer and strong acid or base selected.  The animation draws the corresponding molecules, and if an acid or base is added it enables a button to view the reaction and randomize the positions.  The graph displays the values of the buffer components molarity .  The results of the chemical calculations are displayed at the bottom to further depict the reactions of the created buffer solution. 

## Interactive Simulations for Chemistry Learning: Modeling Buffer Solutions ##

## Software Tools for Development ##
The application is written in a Node.js environment using React for most of the front-end work and Webpack for compilation and testing. Working with Node was not new but starting from scratch was. Learning about dependencies and trying to keep the size of our application from bloating were two difficulties faced early on. Eventually, learning more about Webpack's plugins and other features of Node, I was able to have a moderately sized application that has minimal latency issues.

## Web Application Design ##
The application consists of three display components: Beaker, Animation and Graph.  All of these displays as well as the equations and results are interconnected based on the user inputs from the side menus and calculations that correspond to the selections.  Three main displays can be toggled on/off for users to be able to experience and access all representations of data independently or cohesively.  In addition, the user is able to reset the application to begin the simulation again. 

[[images/LabSim.png]]
_Figure 1: LabSim Web Application Screenshot_

### User Input Menus ###
The user interaction with the application is handled by two main input menus.  These menus control the various user selections to configure the desired buffer solution.  The simulation consists of the buffer selection menu and the strong acid or base selection menu.

[[images/Menus.png]]

_Figure 2: Selection Menus_

**Buffer Selection**

The buffer selection menu is comprised of buffer type selection, which is a list of four checkboxes corresponding to the four available buffer solutions, as well as sliders that control the volume of each component of the buffer. The volume each component must be within ten times of each other.  For example, if one component was set at 500mL, the other cannot be less than 50mL.  Once the user selects from these options, the “next” button would advance the user to the strong acid and base selection menu. 

**Strong Acid / Base Selection**

The strong selection menu consists of 3 options, none, a strong acid (HCl) and a strong base (NaOH). After selecting either the acid or the base, a slider is available to specify the amount to add into the buffer solution.  Within this menu, the user has the option to return to the buffer selection menu or reset the simulation.

### Beaker and Equation ###
The beaker display consists of a 2D graphic of a chemistry beaker and pH dropper.  The volume of the solution increases and decreases with the selected volumes of the buffer and strong acid or base by converting the change of mL into a change in pixels.  The dropper displays the current pH of the solution, which is calculated using a formula. This formula uses the quadratic formula with a, b, and c being two molarities and a dissociation constant. The result is a variable x which, when the negative log is taken, returns the pH.

_Table 1: Buffer and Reaction Equations_

[[images/EquationTable.png]]

The equation display consists of four different buffer equations and a strong acid and base reaction equation for each that are listed in Table 1.  Above the equations, 2D representations of the molecules are displayed to further illustrate the equations.  The 2D graphics are of each molecule is individual and then combined when creating various configurations from the user inputs.  Each molecule is drawn by calling the corresponding function that sets the correct size, shape, color and charge.  The compounds are drawn by a combination of molecule functions to form the correct shape configurations. Ex: Drawing NH4Cl would draw 1 N molecule, 4 H molecules at 90° and 1 Cl molecule.

### Molecule Animation ###
The second display of the application is the molecule animation.  This display consists of a 3D canvas and three buttons that are rerendered based on the selected buffer and strong acid or base.

_Table 2: Molecule Shape and Color_

[[images/Molecule_ShapeColor_cropped.png]]


[[images/MoleculeDesign1.jpg]]
_Figure 3: Molecule Design and Configurations_

**Canvas and Molecule Creation**

The molecule animations are built using react-three-render library to utilize the functionality of three.js.  The creation of each molecule is based on provided specifications in Table 2 as well as the diagram of the configurations of the various chemical compounds in Figure 3.  Based on the buffer selected, the corresponding scene is drawn on the canvas.  Each scene creates the molecules that are a present within the current solution. 

**Animation**

When the molecules are drawn on the canvas, they are placed in random locations rotating around the z-axis.  The “Randomize” button re-randomizes the locations of the molecules.  The “React” and “UNreact” buttons are disabled before either an acid or base is added into the scene.  Once either HCl or NaOH is added, the buttons will show the corresponding reaction.  The reaction buttons isolate the participating molecules and shift their position to the center of the canvas to show the reaction. The unreact button randomizes the isolated molecules in order to show the reaction again.  

### Graph ###
The graph displays the initial molarity of the reactants. When volume, buffer identity, or strong acid/base is changed, those changes are reflected in the graph. The graph is built using the d3plus-react library. For some time, there was an issue with too many re-renders being issued by the changing volumes which, in turn, made it harder to accurately set the volume but this problem was solved by not changing the volume until the mouse is released. 

### Results ###
The results table holds the information for the lab. Each table cell has a corresponding value below it which updates when the state values are changed. The values displayed are: pH, Ka (dissociation constant), pKa, and the final molarity of the weak acid, conjugate base, and strong acid/base if it is present. 

## Software Engineering Code of Ethics and Professional Practice ##
### Principle 1: _PUBLIC_ ###
**1.01** _Accept full responsibility of their own work._

This principle applies within this project as each member logged and tracked their individual work and contributions using a journal on GitHub.

### Principle 2: _CLIENT_ ###
**2.06** _Identify, document, collect evidence and report to the client or the employer promptly if, in their opinion, a project is likely to fail, to prove too expensive, to violate intellectual property law, or otherwise to be problematic._

As the desired functionality of the application was more clear, we were able to provide and discuss various changes with our sponsor in order to produce a functioning and acceptable piece of software that met their requirements. Some of the problematic areas were with the molecule animation and input constraints.

### Principle 3: _PRODUCT_ ###
**3.02** _Ensure proper and achievable goals and objectives for any project on which they work or propose._

The goals that were outlined to be completed for the development sprints were given appropriate time allotted, reflected the experience of the developers, and presented a reasonable workload distribution.

**3.07** _Strive to fully understand the specification for software on which they work._

The software specifications required a basic understanding of chemistry, so as a team, we worked closely with our sponsor in order to implement the key features desired for the proposed application.

**3.08** _Ensure that specifications for software on which they work have been well documented, satisfy the user’s requirements and have the appropriate approvals._

The contributions that were made by each team member are documented through the various reports, git repository and the weekly meetings we had with our sponsor.

### Principle 7: _COLLEAGUES_ ###
**7.02** _Assist colleagues in professional development._

Throughout the course of the semester and project, we each needed to conduct outside research and learn about various topics and strategies in order to implement the desired features. We found certain areas and skills that each person excelled at and delegated our tasks based on those skills. These included both software writing, task management and organization.

**7.03** _Credit fully the work of others and refrain from taking undue credit._

For this project, we each documented days, hours and task that were completed through online journals. Our specific code contributions are visible with the git commits within our project repository.

**7.04** _Review the work of others in an objective, candid, and properly-documented way._

We conducted various peer evaluations that allowed us to review the work of our other team members, as well as some of our conversations during our team meetings. 

### Principle 8: _SELF_ ###
**8.01** _Further their knowledge of developments in the analysis, specification, design, development, maintenance and testing of software and related documents, together with the management of the development process._

With this project, each team member was able to gain experience with the process of building a piece of software from start to finish.  We were required to complete various reports and tasks to track the progress and production of the application, which assist our personal growth in areas of development besides writing code.

## Teamwork Reflection ##
Overall, our team scheduled weekly meetings with our sponsor in addition to team meetings in order to keep communication and update all members on individual progress and intended progress.  Each team contributed various components and dynamics to our development process that assisted in the presentation of our final application.  Our team was most successful when we had a clear and achievable set of tasks delegated and outlined because it promoted a cohesive group environment.

### Individual Reflections ###
**Matt**

Through the course of this capstone I feel I now understand myself better as a developer, leader, and team member. Fulfilling each role at the proper time and with the proper motivation was a task that I managed but still have much room for improvement with. Balancing realistic design goals with the actual rubber-meeting-road code changes was a balance I hadn't much practice with. This project was an excellent test in long- and short-term goal setting.

Building off of previous internship and academic experience, I was able to help start my team off with a development environment. From this point, trying to define a logical breakdown of the work was a continuous issue. By the end of sprint 2, as a team, we got together and fleshed out who would "own" certain parts of the application and this ended up serving us very well.

In the end, I was able to help get the project started, layout the components, and make the graph, results table, as well as periodic code re-writes and clean-up. On my own, however, most of this would have been impossible or, at the very least, much more difficult if it weren't for my team members. Kaye played a key role in managing the documents that we turned in as well as the presentation slides while still making great strides on her animation. Jake was crucial in making the detail-oriented changes to the user input panel as well as making the final demo video. 

I was very happy to be placed with the team members I got and I am proud of the final product. Working with a Professor was a big help too, Professor VandenPlas was truly nothing but complimentary of our work and I am thankful for her encouragement. 


**Kaye**

The work done for our capstone project has offered many new experiences for me that have assisted in my success and growth as a software developer.  As I was in the midst of creating a piece of custom software, I was able to appreciate the amount of information that my education at GVSU provided as well as have the opportunity to work in a real life scenario.  

For this application, I worked mostly on creating the 2D and 3D graphics.  The previous semester I was able to take a Computer Graphics course.  The information I learned in this class was extremely helpful in my success with creating the molecule animations as well as the various other graphical components.  

This project allowed to me become a more accountable group member by requiring me to manage my own contributions towards the project using git, GitHub wiki journals and ZenHub to handle opening and closing issues as well as assigning reasonable effort values.  Some of these tools were new to me, but became easier to use as the semester progressed.  This experience allowed me to use many of my strengths as developer and as well improve my weaknesses.

**Jake**

I came into this semester fresh off a pretty successful internship doing business intelligence, which as it turns out, is a lot of back-end database work (SQL stuff). I had gotten pretty good at it over the course of the few months, and I was excited to get to work on a project where I could use that skillset to be an asset to my team. Unfortunately, this project had no back-end to it whatsoever. It didn’t turn out to necessarily be a bad thing; although my area of relative expertise wouldn’t end up being utilized, I was forced to adapt and learn about so many other things. 

I feel that I’ve grown a lot via this project in a few ways. First off, I feel I have a much better understanding of how JavaScript and some of its libraries work, particularly react and webpack. Having to do so much reading and testing early in the semester forced be to attain a level of understanding that I wouldn’t have gotten from learning it leisurely or even doing a lower priority project in some other class; the pressure of this project was a great way to learn quickly. Secondly, this class certainly strengthened my understanding of Git. I’m a bit embarrassed to say that I had no clue how to do a merge before I started this class, simply because I’ve only ever worked on Git repos alone and never worked on separate branches. This experience helped a lot in my understanding of proper issue tracking and version control. Lastly, I’ve never worked with other developers on a project for this long. Matt and Kaye are great developers, albeit with different styles and ways of thinking. Figuring out the best way to work with them has helped me understand just how important cooperation between teammates is in this field.

At the end of the day, I feel I made adequate contributions to the project. I did most of the UI work and input selection menus, as well as formatting all of the equation displays. I also made vast improvements to the beaker and, using feedback from the class, made changes to improve the general look and feel of the project. There’s a lot more I could’ve done, but I’m proud of the work I did, and I feel like we have a strong and cohesive product here.

## Conclusions ##
By the end of the course, our team was able to produce a functional web application that simulates buffer solutions.  The beginning portion of our process required outside research to learn new stacks, environments and chemistry vocabulary.  Our sponsor was incredibly helpful and available for any information we needed as well as to provide any details for various components and functionalities of these components. Without her cooperation and excitement, this development process would have been more difficult and less rewarding.  

Our product, LabSim, has met a majority of the initial requirements and functionality outlined by our sponsor.  The goal of the application was to combine the best parts of various resources for modeling buffer solutions into one application and with our final product this was achieved.  

### Major Challenges Encountered ###
The majority of the challenges that our team encountered were a result of some learning curves as well as understanding the functionality for certain features.  Two of our team member were unfamiliar with React.js and this contributed to our slow progress in the beginning of the semester.

Another common challenge centered around the animation of the molecules.  Because of the nature of the chemical molecules, there are many different configurations and conditions that alter how and what needs to be drawn.  After many iterations and research as well as discussion with our sponsor, we were able to implement a basic animation display.  This display features a basic visual that represents the movement of the molecules within the different buffer and acid or base selection combinations.  

Some other general challenges that we encountered were understanding the proper vocabulary and outcomes that needed to happen based on the chemistry as well as team management.  Besides the learning curve in the beginning of the project, we also were still trying to understand our specific team dynamic.  As the semester progressed, our different skillsets became apparent and we were able to become a more functional and cohesive team.  

### Future Work ###
Interactive Simulations for Chemistry Learning: Modeling Buffer Solutions was proposed as the first of a suite of simulations that the GVSU Chemistry Department would like to make and use as tools within the classroom.  For future work, more simulations could be developed to demonstrate other fundamentals in chemistry.  There are also various improvements that could be done on our current application, such as the molecule animations and some other UI layout changes. 

### Keys to Success ###
Overall, the education that experiences that we received being computer science majors at GVSU allowed for many of the successes with our capstone work.  The course work from various classes provided some of the information had skills that were needed in order to produce a working piece of software by the end of semester.  Our team was most functional and productive when there was a clear division and outline of various tasks that needed to be completed.  Upon reflection, our team could have been more successful near the beginning of semester by doing more thorough project planning and task management.  Successful team projects are always ones that are carefully planned coordinated so all members understand when and what needs to be completed.  