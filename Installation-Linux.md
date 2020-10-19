# PySIT installation on a Linux machine

1. Create conda environment for PySIT:

```sh
conda create -n pysitenv numpy scipy matplotlib pyamg
conda activate pysitenv
```
2. Install an MPI distribution and mpi4py

If you are administrator on your machine, official repos provide several implementations of MPI. You can install the one you prefer:

``` sh
sudo apt install libopenmpi-dev 
# Or
sudo apt install mpich
```

Otherwise pip will install it automatically as a dependence of mpi4py.

```sh
pip install mpi4py
```

2. Install petsc module and its dependencies

On Debian like distributions, petsc is in the official repo. If you are administrator on your machine, you can use your package manager to install it:

```sh
sudo apt install petsc
```

Otherwise petsc is also available in pip. **Warning**: You'll receive several error saying that petsc can't be built as a wheel, but pip should manage to install it anyway.

```sh
conda install petsc
```

3. Install petsc4py

```sh
pip install petsc4py
```

4. Install PySIT

```sh
cd <pysit/folder>
pip install -e .
```