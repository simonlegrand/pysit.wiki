# PySIT installation on OSX

Once this repo cloned:

1. Create conda environment for PySIT:

```sh
conda create -n pysitenv numpy scipy matplotlib pyamg
conda activate pysitenv
```

2. Install petsc

```sh
brew install petsc
```

This step should install dependencies, among which gcc and MPI.

3. Install mpi4py

Since an MPI implementation is now present on your machine, the pip install procedure of mpi4py will find it and link mpi4py against it.

```sh
pip install mpi4py
```

4. Install petsc4py

Since petsc is already installed on your machine, you have to tell petsc4py where to find it to link against it. For example, if your brew install is ``/usr/local``:

```sh
export PETSC_DIR=/usr/local
pip install petsc4py
```

5. Install PySIT

We have encountered troubles with the use of the ``-fopenmp`` option to compile, you may need to remove it from the options specified into the setup.py file at the root of the repository.

```sh
pip install -e .
```






