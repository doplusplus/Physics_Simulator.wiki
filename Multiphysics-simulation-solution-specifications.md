#General  features:
- Model creation from input
- 2D or 3D simulation from a model
- Simulation output in form of text file, graphical display, database entry
- Graphical display of simulation from database or text file(csv?)
- Simulation reverse (create a setup giving which would give the same result)
- Allows real time(24hz), precision and custom mode simulations
	- Real time should allows scene to be update 24 times per second minimum.
	- Precision mode will guarantee the following accuracy and range: hydrogen atom diameter, moon to earth distance
	- Mix mode will allow a user defined performance constraint (super user)
- Supports collision detection
- Supports creation of Material Points and Rigid Solids
- Supports creation of mechanical actions(customizable via mathematical expression)
- Selectable time step

#General User interface specs:
- Integrates a graphical interface
- Can be used from a console
		-> Allows super users functionalities