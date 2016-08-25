## Running the Play server (production)

**WARNING:** The production server should not be restarted often, and we should all agree to do so. This could happen when: 

* The dev branch has reached maturity, and we want to make that code live for the rest of the world consuming the API
* The production server has crashed or is not functioning properly 

If you are going to restart the production server, you should ask first on Slack in #portaldev by notifying @everyone, and then only do so if there are no objections. 

### Starting the Play server

Clean, compile, and generate the start script:

```
cd /home/portaldev/api_public_prod/portaldev
./run_activator.sh
```

Once that has finished, you can start the production server by: 

`./run_api_public_prod.sh`

### Stopping the Play server

Find the running process and kill it.

```
pgrep -f "java.*api_public_prod.*" -a
# look at the command line to verify it's the api_internal_dev server
# first number is PID, do kill <pid> to terminate it
```

## Permissions

In theory, the /home/portaldev/api_public_prod/ directory has setgid and default ACLs set such that: 

* Directories and files are always created with www-portaldev group
* Directories are always rwx for group www-portaldev
* Files are always rw for group www-portaldev

If you create an executable for some reason, however, you will need to make sure to set it to executable for group, in case someone else needs to run your script: 

`chmod g+x your_script.sh`