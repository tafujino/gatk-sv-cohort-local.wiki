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

The utility tools are written in Ruby. You need to install the Ruby gems used in the tools.

Install Bundler if you have not already installed it.

```
$ gem install bundler
```

Install the Ruby gems.


```
$ bundle install
```

# Downloading the Resources

Download the resource files (such as a reference) from Google Cloud Storage.

For example, if you want to download the resources to `resource` directory, run the following.

```
bundle exec ruby script/prepare_resources.rb resources
```

The download destination can be any directory.

(During the downloading process, you will encounter several error messages. This is an expected behaviour and basically you do not care about them.)

Aftr running the script, files `workspace/data/workspace.tsv` and `workspace/data/dockers.json` are generated in addition to the resouce files. The former is a table describing data used in the workflow. The latter contains Docker image paths called from the workflow.

Under `workflow_configurations` directory, JSON files that define the inputs/outputs of WDL scripts are created.

These TSV and JSON files are compatible with the file format used in Terra platform.

## Dependency

* Ruby (tested with 3.3.4)
* Python (tested with 3.10.5)
* gcloud CLI

# Caching Apptainer Images
