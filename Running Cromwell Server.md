Programs and settings related to Cromwell server are placed under `cromwell` directory.

```
$ cd cromwell
```

The default configuration file for Cromwell is `nig-pg.conf`, tuned for NIG (National Institute of Genetics, Japan) supercomputer environment. You should modify it according to your environment. For example, if you need to run jobs inside a specific Slurm partition or nodes, you have to add `-p` or `--nodelist` options to `sbatch` command. If you need to change the port number of Cromwell server (8000 by default), you can [manually specify the port number](https://cromwell.readthedocs.io/en/latest/Configuring/#server). (In that case, you have to modify the port number in `cromwell/network.json` to the same number.)

Start a Cromwell server by the following script. You should run the Cromwell server in the same node where the MySQL server is running, as they communicate with each other.

```
$ ./run_cromwell_server.sh
```

In a real situation, it is recommended to run this under the control of job scheduler (for example, by using `sbatch` in Slurm, adding option like `-c 16 --mem 40G`).

## Dependency

* Java (tested with openjdk 22.0.1-internal 2024-04-16)
