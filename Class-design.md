# Class level interactions

The following diagram shows the modules main classes and their interactions between.  
   

- The "update" procedure of the "Scene" class is made virtual in prevision of the second milestone (adding other physical elements). The base method will nevertheless be implemented as it will be reused in other cases on one hand and we want to instantiate the physical element object on the other hand.

- In the "Physical element" constructor, the "application" member of "Force" is to set as pointing to the "Position" member

- "Sim Parameters" contains data detached from "Scene" to allow more flexibility should the application be extended.