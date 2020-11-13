Use PySIT
=========

First activate the environment you created at installation step:

``` bash
conda activate pysit-env
```

You can find several example into the [test](https://github.com/simonlegrand/pysit/tree/master/tests) directory. The easiest way to execute them is to copy one of these example and to run it with:

```bash
python <name.py>
```

For the parallel examples

``` bash
mpirun -n <nb_process> <name>.py
```

Visualization
-------------

A visualization script can be used to generate plots of the results of the layer-sd-ref.py example. Simply run the script with the directory of the results as argument:

``` bash
python visualize.py <res_dir>

It will create a folder into <res_dir> filled with the generated plots.