In order to perform a reaction you should follow these steps:
## 1. Generate Inputs
All input-related files are placed in "data" folder.
* You need to create an initial configuration file (.gro) of your mixture system, name it "box.gro" and place it in "data" folder.
* Edit file "inputs.txt" according to its help file (these are input information for the process). 
* Edit file "new_angles_parameters.txt" according to its help file (information of new angles which are formed during the reaction).
* Edit file "new_dihedrals_parameters.txt" according to its help file (information of new dihedrals which are formed during the reaction).
* Edit files "existing_bonds.txt", "existing_angles.txt", and "existing_dihedrals.txt" according to their help files (information of 
  existing bonds and constraints, angles, and dihedrals which should be modified after the reaction, in case you have any).
* Edit file "break.txt" and add the bonds that should be broken during the reaction (based on beads names) and their probability.
* Edit .mdp files for your simulations. 
  * "martini_em" is for minimization steps.
  * "martini_eq" and "martini_run" are for the initial relaxation of the box before starting reactions. In case you want to perform your own 
    designed relaxation steps you can edit "scripts/pre_relax.sh" file.
  * "martini_eqxl" is for a short equilibration step between each loop of reaction.
  * "martini_eqxl1" is for a very short equilibration step in case the reaction causes high energy spots and yot need a pre-relaxation (probably with lower timesteps) before the relaxation step (martini_eqxl). This step is only performed if the relaxation step (martini_eqxl) cannot be done solely.
* Place your itp files of constituents (reagents and solvents) in "data" folder.
## 2. Initial Relaxation
In this step, a single topology file of the whole system is generated and the simulation box (which is consisted of raw materials) is 
equilibrated before switching on the reactions. To this end, you just need to run the file "run_first_relaxation_only.py" in "scripts" 
folder. In case you have an equilibrated structure, modify the "pre_relax.sh" and its .mdp files in a way that a very small relaxation step takes place and produces the required files.
## 3. Start the Reaction Loops
In each loop of the reaction, the distance between reacting species is measured and the reaction takes place in case the desired conditions 
(which are specified in inputs) are fulfilled. To this end, you just need to run the file "run_the_loops_only.py" in "scripts" folder.
In case the last loop had crashed/stopped and you want to resume the loops again, or when you want to resume reactions from some 
previous loops, you need to edit "data/inputs.txt" file and run "run_the_loops_only.py" again.

By default, all files produced during 'mdrun' (except .gro file) are deleted at the end of the program. If you need them, you can deactivate the deletion in the last lines of the "run_the_loops_only.py" file.
 