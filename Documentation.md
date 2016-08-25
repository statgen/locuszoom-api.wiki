#### Install ruby 2.2.3

This method lets you install whatever version of Ruby you'd like, and install gems into your home instead of the system directory. 

You should not install ruby 3.0 or higher, as there are no headers available for it on the machine (and no apt-get packages for them either.) Probably could find them somewhere, or get a PPA to install them, if you want to go to that trouble.  

Install this: https://github.com/rbenv/rbenv#installation

Then, install ruby (it goes into your $HOME under $HOME/.rbenv/): 

```
# Installs ruby 2.2.3
rbenv install 2.2.3

# Sets ruby 2.2.3 to be your used version 
rbenv global 2.2.3
```

#### Set header path for building native extensions

For some reason portaldev has ruby headers in the wrong location. You can fix it by putting the correct header path into your PATH: 

```
echo 'export PATH="/usr/include/ruby-2.0.0/:$PATH"' >> ~/.bashrc
```

Then rehash or logout/login. 

#### Install bundler for ruby

This is apparently some type of dependency manager / build tool for Ruby. 

```
gem install bundler
```

#### Get Slate

`git clone https://github.com/tripit/slate.git`
#### Install ruby gems

```
cd slate

# This installs ruby gems into vendor/bundle directory instead of globally
bundle install --path vendor/bundle
```

#### Switch to a new branch

You don't necessarily have to do this, if you don't want to pull changes from them down the road and make it easier to merge your changes on top of theirs. 

`git checkout -b my_updates`

I get the impression their code will need work in the future... probably a good idea to do this. 

#### Copy doc files into Slate

From this repository (the T2D portal one), copy `docs/index.md` on top of the `source` directory in your slate repo: 

```
cp -pf /path/to/T2DPortal/docs/index.md /path/to/my_slate_repo_clone/source/
```

#### Build docs

Now you can either 1) start a middleman server that watches the documentation for changes, and serves them up on localhost, or 2) build the docs statically. 

To start the middleman server: 

```
bundle exec middleman server
```

If you're on OSX, you'll need to specify the node JS runtime (and Node installed), otherwise it will hang and serve nothing: 

```
EXECJS_RUNTIME=node bundle exec middleman server
```

Node can be installed via homebrew (`brew install node`) or by grabbing it from their [website](https://nodejs.org/en/). 

Now you can open up the docs in your browser at `http://localhost:4567/`. 

To build static docs (to copy to web server on portaldev, for example): 

```
bundle exec rake build
```

#### Publishing the docs

Copy the docs to the web server root: 

```
cp -rf /path/to/slate/build/* /var/www/docs/api/v1/
```