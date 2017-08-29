Attendees: Giannis, Chaitanya, Yukteshwar

The meeting played the role of a demo where the whole flow was executed on Stampede 2. This way Giannis tested the information provided by Chaitanya and Yukteshwar for the execution could be replicated.

The instructions are the following:

1. DEM compile: make micstam
2. Simple execution: 
	1. DEM execution: 1 node:ibrun lmp_micstam -in in.* >output.log
	2. cp DEMdata/post/collision200000.atom PBMdata/sampledumpfiles/collision200000.68_200
	3. cp DEMdata/post/impact20000.atom PBMdata/sampledumpfiles/impact200000.68_200
	4. Generally, the collision and impact files that are moved to the PBMdata folder should first be in a folder named "sampledumpfiles" and secondly their extension renamed from ```.atom``` to ```.<a>_<b>```, where ```a``` is the number of cores used to execute DEM and ```b``` the diameter.
        5. PBM execution: 1 node: PBM uses 16 MPI processes, the rest of the cores will be used for OMP threads. Execution: ``` ibrun -n 16 -o <OMP_NUM_THREADS> ./model.out <coresDEMexecuted> <diameter> >output.txt```

Immediate TODOs for Giannis:
 - [ ] Break the lines in the paper.
 - [ ] Create a RP script and commit it with the same simple execution scheme as the example.

Immediate TODOs for Chaitanya:
 - [ ] During the demo, the PBM executable did not give the correct results. as an output. Chaitanya is to check and debug. The development will be tracked by an issue