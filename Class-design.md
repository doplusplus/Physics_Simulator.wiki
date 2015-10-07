## Class level interactions

The following diagram shows the modules main classes and their interactions between.  
   
![Class level interactions](https://cloud.githubusercontent.com/assets/13218942/9721500/18151426-5593-11e5-8849-25269bea9d3b.png)

## Simulation Unit
The following diagram gives an overview of the classes of the Simulation Unit which will be detailed later on.  

### Core modules  
![Simulation Core](https://cloud.githubusercontent.com/assets/13218942/10325907/560c01c0-6c8d-11e5-9d16-e4d8abafe41b.png)

### Scene class
![Simulation Unit Classes V2](https://cloud.githubusercontent.com/assets/13218942/10325908/560d396e-6c8d-11e5-9cef-e4bed7a3c0e9.png)

### 

### Notes:
- The "update" procedure of the "Scene" class is made virtual in prevision of the second milestone (adding other physical elements). The base method will nevertheless be implemented as it will be reused in other classes and also we want to instantiate the physical element object on the other hand.

- In the "Physical element" constructor, the "application" member of "Force" is to set as pointing to the "Position" member

- "Sim Parameters" contains data detached from "Scene" to allow more flexibility should the application be extended.

### Classes details

* Level 0  
  - Point  
This classes models a point in a 3 dimensional space and is characterized by its Cartesian coordinates x, y, z.  
  
  Public functions: 
  set(x,y,z) // place the point a the coordinates (x,y,z)  
  nullify()  // set the point at the origin, used as initializer  
  +,-,/,*    // allows simulteanous linear operations on each variable
  - Vect  
  Vect represents a mathematical 3-dimensional vector and is characterized by its Cartesian coordinates x, y, z.  
  
  Public functions:  
  set(x,y,z) // place the vector a the coordinates (x,y,z).  
  nullify()  // set the vector at the origin, used as initializer.  
  /          // scalar division.  
  - Sim. parameters  
  It encapsulates the simulation duration and the computational time step.  

  Public functions:  
  getters and setters

* Level 1
  - Force
  - Velocity

* Level 2
  - Physical element
  - Material point

* Level 3
  - Simulation Unit