**Note:** these instructions used to require conda/miniconda, but this approach turns out to be simpler, and is compatible with linuxbrew. Typically conda/linuxbrew do not agree with each other. 

First you will need to create a python virtual environment: 

```
virtualenv -p /usr/bin/python venv
```

The `-p /usr/bin/python` tells virtualenv to use the system installed python, rather than the one you may have installed in your own linuxbrew (or conda, etc.) 

Then activate it (you must be using bash shell): 

```
source venv/bin/activate
```

And now install packages: 

```
pip install -I -r requirements.txt
```

Finally, run the server while the env is still activated (`run_gunicorn_prod.sh` or `run_gunicorn_dev.sh`). 