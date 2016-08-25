## Running the flask server (development)

Before restarting the server, send a message to @everyone on the #portaldev Slack channel to let us know the server will be restarted. 

### Starting the server

Clean, compile, and generate the start script:

```
cd /home/portaldev/api_flask/

# Activate environment with packages
source activate ./cenv

# Run the server
./run_gunicorn_dev.sh
```

That script starts the server on a different port than the production server (58080) and redirects logs to a different log file as well. 

### Stopping the server

Find the running process and kill it.

```
# First run this: 
ps uxf 

# Look for "/bin/bash ./run_gunicorn_dev.sh"
# Then kill that PID
```

## Permissions

In theory, the /home/portaldev/api_flask/ directory has setgid and default ACLs set such that: 

* Directories and files are always created with www-portaldev group
* Directories are always rwx for group www-portaldev
* Files are always rw for group www-portaldev

If you create an executable for some reason, however, you will need to make sure to set it to executable for group, in case someone else needs to run your script: 

`chmod g+x your_script.sh`