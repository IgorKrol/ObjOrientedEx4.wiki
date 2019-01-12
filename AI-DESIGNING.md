**AI DESIGNING:**
For this 'Game' to run by itself, some new classes will be needed. those classes should focus mostly on algoritem to help our 'AI' making rotation decision based on 'closest' fruit to 'main pacman'.

CLASS Meta_Data_Analyze: this class will get 'Game' meta_data and will analyze and initiate it's own parametars. this class main purpose is to keep track of all info and keep it organized and ready to use.

CLASS Short_path_Analyze: this class will calculate 'matrixBoard' based on analyzed meta_data.
in order to get 'matrix', we need to calculate the path between 'main pacman' to all 'fruits' considering 'Black boxes'

CLASS rotation_Decision: this class will manage all other classes and make rotation decision based on them, in addition this class might make 'Menuvar' decision to get away from ghosts.
