# Cloning the repository

First, clone this repository.

```
$ git clone <THIS REPOSITORY>
```

Workflow `gatk-sv-local` is registered as a git submodule and can be retrieved by the following.

```
$ cd gatk-sv-cohort-local
$ git submodule update --init
```

# Installing Ruby Gems using Bundler

Because the utility tools are written in Ruby, you need to install the Ruby gems used in the tools.

Install Bundler if you have not already installed it.

```
$ gem install bundler
```

Move to `gatk-sv-cohort-local` directory and install the Ruby gems.


```
$ bundle install
```

# Downloading the Resources

Download the resource files (such as a reference) from Google Cloud Storage.

The download destination can be any directory. For example, if you want to download the resources to `resource` directory, run the following.

```
$ bundle exec ruby script/prepare_resources.rb resources
```

(During the downloading process, you will encounter several error messages from gcloud CLI. This is an expected behaviour and basically you do not need to care about them.)

After running the script, `workspace/data/workspace.tsv` and `workspace/data/dockers.json` are generated in addition to the resouce files. The former is a table describing data used in the workflow. The latter contains Docker image paths.

Additionally, JSON files that define the inputs/outputs of WDL scripts are created under `workflow_configurations` directory.

These TSV and JSON files are compatible with the file format used in Terra platform.

## Dependency

* Ruby (tested with 3.3.4)
* Python (tested with 3.10.5)
* gcloud CLI

# Caching Apptainer Images

We suppose you to use Apptainer as a container platform. It is highly recommended that you build and store the Apptainer images before starting the GATK-SV workflows (Although Apptainer automatically tries to build the images during a workflow run, it may fail if the memory allocated to the backend job is not sufficient).

Build Apptainer images from Docker image paths described in `workspace/data/dockers.json`.

```
$ cat workspace/data/dockers.json | jq 'to_entries | map(select(.key != "name" and .key != "melt_docker")) | .[].value' | xargs -I{} apptainer exec docker://{} echo 'pulled {}'
```

Here, MELT image is excluded from the build target (because it is not required from the current version of GATK-SV and not downloadable due to the permission).
