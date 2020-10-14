# PySIT installation on the CLEPS cluster

1. Create conda environment for PySIT:

```sh
conda create -n pysitenv numpy scipy matplotlib pyamg
conda activate pysitenv
```

2. Load petsc module and its dependencies

```sh
module load gnu8 mpich petsc
```

3. Install mpi4py

Since you have loaded mpich module, the pip install procedure of mpi4py will find the this MPI library implementation and link mpi4py to it.
This implies that everytime you need to use mpi4py, you previously load mpich module.

```sh
pip install mpi4py
```

3. Install petsc4py

The module version of petsc is 3.12, which forces to install the version 3.12 of petsc4py and not the default 3.14 (at the time of these lines), because it seems there has been a change in the API.

```sh
pip install petsc4py
```

4. Install PySIT

```sh
cd <pysit/folder>
pip install -e .
```