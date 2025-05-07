We use MySQL as a RDBMS for storing Cromwell execution history. Scripts that control MySQL server is placed under `mysql` directory.

```
$ cd mysql
```

Initialize MySQL database using the following command.

```
$ ./mysql_init.sh
```

By running this, `.my.cnf` is created under the home directory. (NOTE: The file is overwritten if it already exists.)

By default, the data directory is `/data1/${USER}` and the port number is 33061. You can modify these parameters and the database root password by editing `mysql_params.sh` before running the initialization script. We recommend you to use a low-latency filesystem for the database location.

After running the initialization script, you can start MySQL Apptainer container. [Apptainer instance](https://apptainer.org/docs/user/main/cli/apptainer_instance.html) is used to make container run in the background. After running the container, we can start MySQL server inside the container. The following script launches both the container and MySQL server.

```
$ ./mysql_start.sh
```

This script keeps running in the foreground. In a real situation, it is recommended to run it under the control of job scheduler (for example, by using `sbatch` in Slurm).

To finish the MySQL, stop the above script first. The Apptainer instance is still running in the background and you can terminate this by the following.


```
$ ./mysql_stop.sh
```

## Dependency

* Java (tested with openjdk 22.0.1-internal 2024-04-16)
