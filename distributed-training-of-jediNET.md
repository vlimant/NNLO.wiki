The base command to run is 

> python3 TrainingDriver.py  --loss categorical_crossentropy --epochs 1 --batch 200 --model examples/jedi_torch.py

on [iBanks cluster](https://github.com/cmscaltech/gpuservers#singularity), it can be run within a single node with

> mpirun --prefix /opt/openmpi-3.1.0 -np 3 --tag-output singularity exec --nv -B /imdata/ -B /bigdata/shared/ /bigdata/shared/Software/singularity/ibas/edge-h.simg python3 TrainingDriver.py  --loss categorical_crossentropy --epochs 1 --batch 200 --model examples/jedi_torch.py --cache /imdata/


