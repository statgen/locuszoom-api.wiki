## Running the flask server (production)

**WARNING:** The production server should not be restarted often. This server is used by the type2diabetesgenetics.org portal. 

### Starting the server

Run: 

```
cd /home/portaldev/lzapi_prod/

# Activate environment with packages
source venv/bin/activate

# Run the server
./run_gunicorn_prod.sh
```

### Stopping the server

Find the running process and kill it.

```
# First run this: 
ps uxf 

# Look for "/bin/bash ./run_gunicorn_prod.sh"
# Then kill that PID
```

## Permissions

In theory, the /home/portaldev/lzapi_prod/ directory has setgid and default ACLs set such that: 

* Directories and files are always created with www-portaldev group
* Directories are always rwx for group www-portaldev
* Files are always rw for group www-portaldev

If you create an executable for some reason, however, you will need to make sure to set it to executable for group, in case someone else needs to run your script: 

`chmod g+x your_script.sh`