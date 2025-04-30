# Cloning the repository

Clone this repository.

```
$ git clone <THIS REPOSITORY>
```

Workflow `gatk-sv-local` is registered as a git submodule and can be retrieved by the following.

```
$ cd gatk-sv-cohort-local
$ git submodule update --init
```

# Installing Ruby Gems using Bundler

The utility tools are written in Ruby and you need to install the Ruby gems used in the tools.

Install Bundler if you have not already installed it.

```
$ gem install bundler

```

Install the Ruby gems.


```
$ bundle install
```

# Downloading the Resources

# Caching Apptainer Images
