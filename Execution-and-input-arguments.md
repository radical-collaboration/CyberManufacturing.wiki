### Executing the DEM and PBM simulations.   
1. ```ibrun -n #mpicores -o 0 tacc_affinity (can be not used) $PathToLIGGGHTSexecutable -in in.file > output_liggghts.out```   
2. ```ibrun -n #mpicores -o 0 tacc_affinity (can be not used) $PathToPBMexecutable inFile > output_PBM.out```      
### Executing the scripts: 
1.```python liggghts_input_python.py init_timestep final_timestep min_dia max_dia types_of_particles 
 total_flow_rate solid_density```   
2. ```python liggghts_input_restart_python.py init_timestep final_timestep min_dia max_dia types_of_particles 
 total_flow_rate solid_density```   
3. ```python controllerPBMresourceMain.py init_ts bins1 bins2 pbm_out_path mixingtime init_timestep final_timestep min_dia max_dia types_of_particles total_flow_rate solid_density```   
4. ```python controller_DEMresource_main.py init_timestep types liggghts_output_path min_dia max_dia types_of_particles solid_density```   
5. ```python dummy_DEM.py pasteTo_path last_timestep_index test_number```   
6. ```python dummy_PBM.py pasteTo_path last_timestep_index test_number```   

### Input arguments for the scripts.
**1. LIGGGHTS input file generator inputs:**  
```init_timestep``` is the initial timestep of the simulation. Here it has to be 1 always since we have another 
 restart file generator.    
```final_timestep``` is the final timestep till which the DEM simulation should run.(all other are pre-decided).
```min_dia``` is the minimum diameter of the particles for the DEM sim.  
```max_dia``` is the maximum diameter of the particles for the DEM sim.  
```types_of_particles``` is the # of types of particles in the DEM sim.  
```total_flow_rate``` is the total solid flow rate in kg/hr.  
```solid_density``` is the density of the solid particles in the DEM sim.  

**2. LIGGGHTS restart file generator:**  
all the arguments are the same as the input generator, except -   
```init_timestep``` -  this is the timestep from which the simulation needs to be restarted.( Determined from the PBM_input.json created by the DEM controller).     
```final_timestep``` is the final timestep till which the DEM simulation should run.  
```min_dia``` is the minimum diameter of the particles for the DEM sim.  
```max_dia``` is the maximum diameter of the particles for the DEM sim.  
```types_of_particles``` is the # of types of particles in the DEM sim.  
```total_flow_rate``` is the total solid flow rate in kg/hr.  
```solid_density``` is the density of the solid particles in the DEM sim.  

**3. Controller PBM resource:**    
```init_ts``` it is the time (in seconds) from which it will start monitoring the PBM simulation. ( 0 for 1st execution, 2nd onwards from the PBM_output.json from the last PBM controller execution, others are predecided).    
```compartments``` is the number of compartments used in the simulation.  
```bins1, bins2``` are the number of solid bins used in the PBM sim.  
```pbm_out_path``` is the path to the output directory where the pbm files are printed during the sim.  
```mixingtime``` is the amount of time given in the PBM as input, the controller will monitor but not ask to 
 kill the simulation till mixing time is not over.( from the DEM controller ouput json).    
_All other inputs after mixing time are the same as liggghts restart file_

**4. Controller DEM resource:**  
```init_timestep``` is the DEM timestep (will be a multiple of 50000 for our sims, can be changed in the 
 LIGGGHTS input and restart files) from which the controller will start to monitor the DEM sim. (from the last DEM controller execution, others are pre-decided).       
```types``` is the number of types of particles being used in the DEM simulation.   
```liggghts_output_path``` is the path to output directory of the DEM sims.  
_All others parameters being same as the liggghts restart file_

**5. dummy DEM**  
```pasteTo_path``` path to where the test files need to be copied, should be the same path for the DEM 
 controller.   
```last_timestep_index``` is the last timestep index inside the generated file list. It is returned as a value from the program.   
```test_number``` points to the test number being executed.   

**6. dummy PBM**   
```pasteTo_path``` path to where the test files need to be copied, should be the same path for the PBM 
 controller.   
```last_timestep_index``` is the last timestep index inside the generated file list. It is returned as a value 
 from the program.   
```test_number``` points to the test number being executed.   
### Example of data transfer 
1. Run the DEM file with initial in file. Generate the impact and collision files. All the parameters can be passed as arguments in the RP config file.       
2. Execute the DEM controller simulaneously, with input 0 16 $PATHtoLIGGGHTS_PostDir.   
3. RP will monitor the DEM_status.json file generated in the DEM controller dir.   
4. When the status changes to 1, DEM needs to be killed and the PBM needs to be initiated. In the meanwhile, the PBM_input.json is created. The file contains the mixing time, which will be an input to the PBM Controller.   
5. DEM controller will also create a PBM_input.in file for the PBM executable in the DEM controller dir. This file needs to be transferred to the PBM executable dir before switching to the PBM and the PBM controller.    
6. Execute the PBM and its controller. initial input to the controller script : 0 16 16 $PATHtoPBMcsvDumpDir mixingTime(from the PBM_input.json file).    
7. RP will monitor the PBM_status.json file, once the status changes to 1, the PBM and the controller have to be killed. This will also print a PBM_output.json.   
8. If the status of the PBM_status.json is 1, we need to restart the DEM simulation and the DEM controller. We will need to create the restart file for the DEM before the execution. Inputs to that file : init_timestep ( obtain this from the PBM_input.json with the keyword 'time step') other inputs are already defined in the RP config file.    
9. Repeat till the status changes to 1 or 2. If the status is 1 and we need to restart the PBM and its controller, the init_ts argument of the PBM contoller will be taken from the PBM output json of the last PBM controller initiation, with the keyowrd 'last timestep'.    
10. Repeat this till one of the status files gives status as 2. 2 indicates that all the executions need to be killed and that steady state is reached. Download all data files.