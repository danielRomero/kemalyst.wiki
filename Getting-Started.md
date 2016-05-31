# Installation

1. Install Crystal

You can find instructions on how to install Crystal from [Crystal's
Website](http://crystal-lang.org).  I recommend using
[crenv](https://github.com/pine613/crenv) to manage your crystal versions.

2. Create a Crystal App

```
crystal init app your_app
cd your_app
```
3. Add kemalyst dependency to your shard.yml
```
dependencies:
  kemalyst:
    github: drujensen/kemalyst
    branch: master
  # optional
  pg:
    github: will/crystal-pg
    branch: master
  mysql:
    github: waterlink/crystal-mysql
    branch: master
```
and run `shards update`.

## Usage

1. build the app `crystal build --release src/app.cr`
2. run with `./app`
3. visit http://0.0.0.0:3000/
