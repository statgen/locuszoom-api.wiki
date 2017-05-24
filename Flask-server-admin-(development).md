## Running the flask server (development)

Before restarting the server, send a message to @everyone on the #portaldev Slack channel to let us know the server will be restarted. 

### Starting the server

```
# Run these commands at your shell: 
cd /home/portaldev/lzapi_dev/

# Become the correct user
sudo -u lzapi -s

# Checkout dev and pull to be sure you're on the latest for dev
git checkout dev
git pull

# Activate environment with packages
source venv/bin/activate

# Run the server
nohup bin/run_gunicorn.py dev &
```

That script starts the server on a different port than the production server (7600) and redirects logs to a different log file as well. 

### Stopping the server

Find the running process and kill it.

```
# Run these commands at your shell: 
cd /home/portaldev/lzapi_dev/

# Become root (allows you to inspect all processes, regardless of who created them)
sudo -s

# Run script to find all running servers
bin/find_servers.py

# Kill the PID for the server
kill <PID>
```
Alternatively you can kill the server by port number. The dev server should be running on port 7600. 

```
cd /home/portaldev/lzapi_dev/
sudo bin/kill_server.py --port 7600 --kill
```

## Permissions

Everything under /home/portaldev/lzapi_dev/ should be owned by lzapi at all times. The server should also always be run as that user (see above.) 

You can quickly fix permission issues by doing: 

```
sudo bash -c 'find /home/portaldev/lzapi_dev -print0 | tee >(xargs -0 chown lzapi) >(xargs -0 chgrp lzapi) 1>/dev/null'
```
