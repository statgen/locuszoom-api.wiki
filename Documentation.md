#### Install dependencies

1. Install ruby, `brew install ruby`
2. Install nodejs, `brew install node`
3. Install bundler, `gem install bundler`

#### Slate

Download Slate: 

`git clone https://github.com/lord/slate`

Install necessary ruby gems: 

```
cd slate
bundle install
```

#### Switch to a new branch

You don't necessarily have to do this, if you don't want to pull changes from them down the road and make it easier to merge your changes on top of theirs. 

`git checkout -b my_updates`

I get the impression their code will need work in the future... probably a good idea to do this. 

#### Link the API docs into slate

It's easiest (at least for me) to hard link the `docs/api.md` from this repo as `slate/source/index.html.md`. 

```
rm slate/source/index.html.md
ln -T /path/to/docs/api.md slate/source/index.html.md
```

#### Build docs

```
bundle exec middleman build --clean
```

#### Publishing the docs

Copy the docs to the web server root: 

```
cp -rf slate/build/* /var/www/docs/api/v1/
```