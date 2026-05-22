# Stimela Recipes
Recipe file in the the form of yaml configuration files used for running Stimela.

k8s-recipes: Contains essential configuration files for setting up the Kubernetes(k8s) backend.
- nfs-pvc-dynamic.yaml: setting up the Persistent volume and persistent volume claim.
- k8s-minikube.yaml : for local deployment on minikube for testing
- k8s-dev-demo.yaml : for deployment on the integration cluster.
- fs_debug_dev.yaml: pod debugger

slurm-recipies: Containts the configuration files needed for the HPC SLURM backend.
- stimela-slurm.yaml: SLURM HPC deployment.

stimecipies:  Contains the old school way of setting up configuration files manually. Especially needed for running CASA. If stimela does not support a specific CASA task, write your own yaml files manually. For the latest version checkout [here.](https://github.com/landmanbester/stimecipes.git)
