## Running the flask server (production)

**WARNING:** The production server should not be restarted often, and we should all agree to do so. This could happen when: 

* The dev branch has reached maturity, and we want to make that code live for the rest of the world consuming the API
* The production server has crashed or is not functioning properly 

If you are going to restart the production server, you should ask first on Slack in #portaldev by notifying @everyone, and then only do so if there are no objections. 

### Starting the server

Run: 

```
cd /home/portaldev/api_flask/

# Activate environment with packages
source activate ./cenv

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

In theory, the /home/portaldev/api_flask/ directory has setgid and default ACLs set such that: 

* Directories and files are always created with www-portaldev group
* Directories are always rwx for group www-portaldev
* Files are always rw for group www-portaldev

If you create an executable for some reason, however, you will need to make sure to set it to executable for group, in case someone else needs to run your script: 

`chmod g+x your_script.sh`