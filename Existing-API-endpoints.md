## Production 

* **Host machine:** portaldev.sph.umich.edu
* **Server runs in:** /home/portaldev/lzapi_prod/
* **Config file is:** /home/portaldev/lzapi_prod/etc/config-prod.py
* **Database is:** postgresql://localhost:5432/api_public_prod
* **Stability:** infrequently changing code that has been tested and deemed ready for public use
* **Data:** only public datasets, no private!

HTTP endpoints: 

http://portaldev.sph.umich.edu/api/v1/*

Full docs are located in the repository: [here](https://github.com/statgen/T2DPortal/blob/master/docs/API.docx)

## Development (internal use only)

* **Host machine:** portaldev.sph.umich.edu
* **Server runs in:** /home/portaldev/lzapi_dev/
* **Config file is:** /home/portaldev/lzapi_prod/etc/config-dev.py
* **Database is:** postgresql://localhost:5432/api_internal_dev
* **Stability:** uses dev branch, may not be perfect but should be tested to best of our ability
* **Data:** contains both private data (like METSIM) and public datasets

HTTP endpoints: 

http://portaldev.sph.umich.edu/api_internal_dev/v1/*

Full docs (for the dev API) are located in the repository: [here](https://github.com/statgen/T2DPortal/blob/dev/docs/API.docx)

## Apache proxy

Both prod and dev URLs are created by using Apache directives located in `/etc/apache2/mods-available/proxy.conf`: 

```
# These lines make http://portaldev.sph.umich.edu/api/ actually 
# route to localhost:9000 (the production API server)
ProxyPass /api/ http://localhost:9000/ keepalive=On
ProxyPassReverse /api/ http://localhost:9000/
```