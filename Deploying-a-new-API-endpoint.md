## Branches

New features should be created on their own branches, and pull requests or merges should be submitted master. 

## Typical workflow

`1.` First, clone the repository if you haven't already: 

`git clone https://github.com/statgen/T2DPortal.git`

You should do this in your own home directory, *not* within /home/portaldev/api_flask/. 

`2.` Create a new feature branch **off the dev branch**. For example, let's say our new feature branch is called "`recombination_rates`": 

`git checkout -b recombination_rates dev`

`3.` Try starting up the server and test to make sure it is accepting requests. To do this, I would recommend: 

* Run the `run_quick.py` script from your checked out repository directory. This starts the flask server in debug mode on port 7700. If something is already bound on that port, you could copy the script and modify the port number. 

* Now try asking your server for requests. This is easy with both `curl`, and from within python using the `requests` package. 

For example, with curl: 

```
curl -X GET http://localhost:*your-port-here*/v1/single/
```

If in the future for some reason we start having to submit POST requests with JSON as the query, it would be: 

```
curl -X POST -H "Content-Type: application/json" -d '{"key": "value"}' http://localhost:*your-port-here*/v1/some/route/
```

In python, you can use requests, like: 

```
import requests

# For GET requests
resp = requests.get("http://localhost:*your-port-here*/v1/some/route/")

# For POST requests
resp = requests.post(...)
```

See [this article](http://docs.python-requests.org/en/latest/user/quickstart/#make-a-request) for more on Python requests. 

Now that you've tested your local server for doing your own development, go about making your series of changes, creating files, and committing them, e.g.: 

```
vim new_file.py
git add new_file.py
git commit -a
```

... and so forth. You should test your features as you go. 

If you need to make documentation changes, change `docs/API.docx`. 

`4.` Push your new branch to github: 

`git push --set-upstream origin recombination_rates`

`5.` Submit a pull request to merge `recombination_rates` into `master`. 

## Database changes

The production and development servers run off different databases (though the same Postgres server.) They are: 

1. postgresql://localhost:5432/api_internal_dev
2. postgresql://localhost:5432/api_public_prod

If you need to make changes to the database through the course of development, you should *probably* only modify the `api_internal_dev` database, and **NOT** the `api_public_prod` database. If the production database gets messed up, anyone pulling from our API will have problems. 

Make sure that if you are adding changes to the dev database, that you commit your DB loading scripts and data formatting scripts as well. This ensures we can re-create the dev database at any time if need be. 

In the event you need to completely re-create a database, see the steps below (but this should really not happen often!): 

1. Connect to database
2. Run all of the database creation scripts
3. Run loaders for newly created tables
4. Update any materialized views