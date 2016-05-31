Welcome to the kemalyst wiki!
### WIP (Work In Progress)

[![Build Status](https://travis-ci.org/drujensen/kemalyst.svg?branch=master)](https://travis-ci.org/drujensen/kemalyst)

# Kemalyst

[Kemalyst API documentation](http://kemalyst.drujensen.com) can be found here.

Kemalyst is a yarlf (yet another rails like framework) that is based on on
super fast [kemal](https://github.com/sdogruyol/kemal). The framework
leverages the http handlers which are similar to Rack middleware. The
controllers are also HTTP::Handlers that render the response.  

One of the main differences Kemalyst provides is the ability to chain
controllers in your routes.cr.  For example, you can chain a WebSocket handler
before your Index controller to allow for upgrading the connection for
a specific route.  

The model is a simple ORM mapping and supports MySQL, PG and SQLite.

The views are handled using `ecr` format and several macros to simplify
development.


### Post Install

To keep a similar structure to yarlf, several directories and files will be
installed.  This structure should look familiar to you if your coming from a
Rails background.


## Run with Docker
To run the demo app, we are including a Dockerfile and docker-compose.yml. If
you have docker setup, you should be able to run:
```
docker-compose build .
docker-compose run web crystal db/migrate.cr
docker-compose up web
```
This will download an ubuntu/cedar image compatible with heroku and install all the
dependencies including crystal.  It will also include a postgres db image.

Now you should be able to hit the site:
```
open "http://$(docker-machine ip default):3000"
```
You will need to set a secret for the session.  Run the following
command:
```
crystal eval "require \"secure_random\"; puts SecureRandom.hex(64)"
```
copy the secret and set this in `config/session.cr`.

### Configure App

All config settings are in the `/config` folder.  Each handler has its own
settings.  You will find the `database.yml` and `routes.cr` here. Checkout
the samples that demonstrates a traditional blog site and a websocket chat
app.



## Contributing

1. Fork it ( https://github.com/[your-github-name]/kemalyst/fork )
2. Create your feature branch (git checkout -b my-new-feature)
3. Commit your changes (git commit -am 'Add some feature')
4. Push to the branch (git push origin my-new-feature)
5. Create a new Pull Request

## Contributors

- [drujensen](https://github.com/drujensen) drujensen - creator, maintainer
