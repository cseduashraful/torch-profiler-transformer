conda activate /home/mdashrafulis_umass_edu/envs/rdl
python torch_prof.py


tmux
cntr-b c

tensorboard --logdir=log --port=6006 --bind_all
cntr-b 1



on the login node
conda activate /home/mdashrafulis_umass_edu/envs/rdl
go to sysdl folder 
tensorboard --logdir=log --port=6006


now go to local mac terminal
ssh -N -L 6006:localhost:6006 mdashrafulis_umass_edu@login4.unity.rc.umass.edu


then open chrome
http://localhost:6006


