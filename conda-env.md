[Reference](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)  
  
To create an environment:
```sh
conda create --name myenv
```

```sh
conda run -n albacore read_fast5_basecaller.py -h
```
```sh
conda create --name ribomineren
conda activate ribomineren
conda install -c bioconda ribominer
# process [y]
conda deactivate
# we use conda run command, the -n use the environment name and after the command is the MetageneAnalysisForWholeRegions.
conda run -n ribomineren MetageneAnalysisForTheWholeRegions -h

```
Note

Replace myenv with the environment name.

When conda asks you to proceed, type y:

proceed ([y]/n)?
This creates the myenv environment in /envs/. No packages will be installed in this environment.

To create an environment with a specific version of Python:
```sh
conda create -n myenv python=3.6

# To activate this environment, use
#
conda activate myenv
#
# To deactivate an active environment, use
#
conda deactivate
```
To create an environment with a specific package:
```sh
conda create -n myenv scipy
OR:

conda create -n myenv python
conda install -n myenv scipy
```
To create an environment with a specific version of a package:
```sh
conda create -n myenv scipy=0.15.0
# OR:

conda create -n myenv python
conda install -n myenv scipy=0.15.0
```
To create an environment with a specific version of Python and multiple packages:
```sh
conda create -n myenv python=3.6 scipy=0.15.0 astroid babel
```