# Class level interactions

The following diagram shows the modules main classes and their interactions between.  
   
![Class level interactions](https://cloud.githubusercontent.com/assets/13218942/9721500/18151426-5593-11e5-8849-25269bea9d3b.png)

# Simulation Unit
The following diagram gives an overview of the classes of the Simulation Unit which will be detailed later on.  
  
![Simulation Unit Classes](https://cloud.githubusercontent.com/assets/13218942/9721415/ea423ed0-5591-11e5-9f9f-4bc7baa43aa2.png)

### Notes:
- The "update" procedure of the "Scene" class is made virtual in prevision of the second milestone (adding other physical elements). The base method will nevertheless be implemented as it will be reused in other classes and also we want to instantiate the physical element object on the other hand.

- In the "Physical element" constructor, the "application" member of "Force" is to set as pointing to the "Position" member

- "Sim Parameters" contains data detached from "Scene" to allow more flexibility should the application be extended.

### Classes details

* Level 0  
  - Point
  - Vect
  - Sim. parameters

* Level 1
  - Force
  - Velocity

* Level 2
  - Physical element
  - Material point

* Level 3
  - Simulation Unit