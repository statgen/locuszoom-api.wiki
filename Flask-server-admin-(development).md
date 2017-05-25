## Running the flask server (development)

### Starting/stopping the server

```
sudo service lzdev start
sudo service lzdev stop
sudo service lzdev status
```

The configuration file for upstart is in `/etc/init/lzdev.conf`. 

### Updates / CI

Changes committed or merged into the dev branch on Github will be automatically deployed by Jenkins. The server will pull the new changes, and then restart. 

If for some reason this does not happen (still in testing), you can click on the project in Jenkins, and then click "Scan Repository Now", and it will detect changes on the branch and deploy. 

Ask Ryan or Matthew if you need a jenkins login. 

## Permissions
The dev server runs in /home/portaldev/lzapi_dev/. 

Everything under /home/portaldev/lzapi_dev/ should be owned by lzapi at all times. 

You can quickly fix permission issues by doing: 

```
sudo bash -c 'find /home/portaldev/lzapi_dev -print0 | tee >(xargs -0 chown lzapi) >(xargs -0 chgrp lzapi) 1>/dev/null'
```
