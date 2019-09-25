The base command to run is 

> python3 TrainingDriver.py  --loss categorical_crossentropy --epochs 1 --batch 200 --model examples/example_jedi_torch.py --mode gem --worker-optimizer adam --cache /imdata/

on [iBanks cluster](https://github.com/cmscaltech/gpuservers#singularity), it can be run within a single node with

> mpirun --prefix /opt/openmpi-3.1.0 -np 3 --tag-output singularity exec --nv -B /imdata/ -B /storage/ /storage/group/gpu/software/singularity/ibanks/edge.simg python3 TrainingDriver.py  --loss categorical_crossentropy --epochs 1 --batch 200 --model examples/example_jedi_torch.py --mode gem --worker-optimizer adam --cache /imdata/

to run the hyper-parameter optimization, 2 blocks of 1+2 master+worker

> mpirun --prefix /opt/openmpi-3.1.0 -np 7 --tag-output singularity exec --nv -B /imdata/ -B /storage/ /storage/group/gpu/software/singularity/ibanks/edge.simg python3 OptimizationDriver.py --loss categorical_crossentropy --epochs 1000 --batch 200 --model examples/example_jedi_torch.py  --early "val_loss,~<,4" --checkpoint jedi-3 --mode gem --worker-optimizer adam --cache /imdata/ --block-size 3
