These commands require that conda is installed. You can get conda by either installing [Anaconda](https://www.continuum.io/downloads#linux), or [Miniconda](http://conda.pydata.org/miniconda.html). 

To create a new conda environment for running the server: 

```
conda create -p ./cenv python
```

Then activate it (you must be using bash shell): 

```
source activate ./cenv
```

And now install packages: 

```
pip install -I -r requirements.txt
```

Finally, run the server while the env is still activated (`run_gunicorn_prod.sh` or `run_gunicorn_dev.sh`). 