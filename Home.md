Welcome to the PointSimulator wiki!
This beta version of the wiki will be useful all along the project development.
The illustrations are not intended to follow any specific industry standard.

## Target
The initial ambition of this project is to provide a way to simulate the behavior of a physical object under various forces and initial conditions in a given inertial frame of reference and using a Newtonian approximation of the movement (We won't deal with photon's or any particle without mass).  
A first milestone in the project development is the simulation of point as physical object. Other objects will then be added.
The program can be illustrated as follows:

![SADTish](https://cloud.githubusercontent.com/assets/13218942/9704402/66255280-549d-11e5-9914-2d0121c15bd8.png)

## Workflow
The project workflow is illustrated by the following diagram:  
  
![workflow](https://cloud.githubusercontent.com/assets/13218942/9705649/b802d282-54c3-11e5-8df3-511498d65ade.png)
  
Current phase: Class level architecture definition

## Specifications
- Input: 
    * Elements to simulate and initial conditions (Material Point's position, mass, velocity, constant forces -default to 0). 
    * Environment parameters (friction, gravity, electromagnetic field -default to None/0).
    * Simulation parameters (duration default to 10 s, computational step default to 0.01s, refresh step default to 0.25s).         
- Output: Position and speed as function of time.
- UI: All modelling options and inputs can be provided via graphical interface.
- GUI: A real time graphical display of the physical elements will be integrated. The display clock will be synchronized with the simulation time. The refresh rate will provide the time constraint.
- GUI: Second time constraint: the time between the computation launch and scene display should be smaller than 2s.
- GUI: Simulation time and speed of selected point are to be displayed.

## GUI Design
The GUI will be designed on Qt or Visual Studio express and displayed as follows.  

![main UI](https://cloud.githubusercontent.com/assets/13218942/9666250/dc0082fa-526c-11e5-96cb-7c8604e3ec6d.png)

## Architecture
The architecture diagram can be seen below:  
  
![Architecture diagram](https://cloud.githubusercontent.com/assets/13218942/9682969/652d508a-5303-11e5-8939-25ea972f8504.png)  


## Testing
For this project the testing activity consists in:
- Testing each class and function independently. (unit testing)
- Testing each function within their intended input range 
- Checking the interface between components and data compatibility.
- Confrontation to experimental data

Formal verification will eventually be used in order to ensure the correctness of the simulation module.
