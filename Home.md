
For making AI we need:
* Check which fruit should AI go after.
* What angle to go for the fruit.
* Is there an obstacle in pacmans way?
* if there is, how and where to move around it.
* is there a ghost incoming?
* evading ghost.
For all this we might need classes which are: 
* Algo_Manager: main algo class, manages all other classes and computes the angle.
* Meta_Data_Analyzer: this class will keep all data from game at current time for other classes to use for calculations.
* Geom: Geometry class for all checks and calculations.

Algo_Manager will use Meta_data_Analyzer as main parametar for making decisions with the help of Geom class for calculations.


