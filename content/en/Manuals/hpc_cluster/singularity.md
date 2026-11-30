---
title: Apptainer (Singularity) Jobs
linkTitle: Apptainer Jobs
type: docs
weight: 15
---

## What is Apptainer

In short, `Apptainer` is a program that allows a user to run code or commands within a customized environment.
We will refer to this customized environment as a `container`.
This type of container system is common, the more popular one being [Docker](https://www.docker.com/).
Since `Docker` requires root access and HPC users are not typically granted these permissions, we use Apptainer instead.
`Docker` containers can be used via `Apptainer`, with varying compatibility.

## Apptainer vs. Singularity

`Apptainer` is the new name of the original open source `Singularity` project, which moved to the [Linux Foundation](https://www.linuxfoundation.org/) in 2021.
A separate fork, `SingularityCE`, is maintained by [Sylabs](https://sylabs.io/).
The two are still largely compatible: they use the same `.sif` image format and the same definition file syntax.

**Apptainer is now the preferred container platform on the cluster.** New work should use the `apptainer` module:

```bash
module load apptainer
apptainer --version
```

For compatibility, the `apptainer` module also provides a `singularity` command that runs Apptainer.
This means existing scripts that call `singularity` will keep working after loading `apptainer`.
The older `singularity` and `singularity-ce` modules are still installed for existing workflows, but they are no longer recommended for new work.

If you are converting existing scripts, here are the main differences:

| Singularity | Apptainer |
|---|---|
| `module load singularity` | `module load apptainer` |
| `singularity <command>` | `apptainer <command>` |
| `SINGULARITYENV_<NAME>` | `APPTAINERENV_<NAME>` |
| `SINGULARITY_CACHEDIR` | `APPTAINER_CACHEDIR` |
| `library://` (Sylabs Cloud Library) | No longer available, use `docker://` or `oras://` instead |

## Limitations

Currently we are not supporting Slurm jobs being submitted from within a container.
If you load the container `centos/7.9` and try to submit a job from within it, it will fail.
Please contact support in order to work around this issue.

## How to use Apptainer

You can use Apptainer by running `module load apptainer`.
You can run `apptainer` in an interactive mode by calling a shell, or you can run `apptainer` in a non-interactive mode and just pass it a script/program to run.
These 2 modes are very similar to job submission on the cluster; `srun` is used for interactive, while `sbatch` is used for non-interactive.

### Pulling Container Images

The first step in using Apptainer is to get a container to run inside of. Containers can be custom built (see [Building Container Images](#building-container-images)) or pulled from a registry such as [Docker Hub](https://hub.docker.com/).

For example, if you wanted to run your program within an Ubuntu environment you could use the following command to pull Ubuntu 22.04:

```bash
module load apptainer
apptainer pull docker://ubuntu:22.04
```

This will create an image file called `ubuntu_22.04.sif` in your current directory.

Note that the environment within these containers will be limited, mainly you lose the ability to use the module system. This is expected, as the environment (and the operating system) within the container will be different than the one we are running on our nodes. Even if you are able to get the modules mounted within the container, compatibility can not be guaranteed as different library versions and packages might be present within the container that the modules were not compiled with.

#### Cache Directory

Apptainer caches downloaded image layers in `~/.apptainer/cache`. This can quickly use a lot of your home directory quota. To avoid this, point the cache to your bigdata space:

```bash
export APPTAINER_CACHEDIR=~/bigdata/.apptainer/cache
```

You can add this line to your `~/.bashrc` so it is always set. The cache can be cleared at any time with `apptainer cache clean`.

#### Accessing Your Files (Bind Paths)

By default, Apptainer makes your home directory (`/rhome/$USER`), your current directory, and `/tmp` available inside the container. Other cluster paths, such as `/bigdata`, are **not** available unless you bind them with the `--bind` option:

```bash
module load apptainer
apptainer exec --bind /bigdata ubuntu_22.04.sif ls /bigdata
```

To bind the same paths every time, set the `APPTAINER_BINDPATH` environment variable instead (for example in your `~/.bashrc`):

```bash
export APPTAINER_BINDPATH=/bigdata
```

#### HPCC Provided Images

In an attempt to preserve some legacy software, we created a CentOS 7 image that integrates with the old CentOS 7 modules. Access to the CentOS 7 container can be granted by running `module load centos/7.9`. This will set the `CENTOS7_SING` environment variable, which is the location of the CentOS 7 container image. Usage examples of the CentOS 7 image are in the below sections.

### Building Container Images

**Custom containers can now be built directly on the cluster.**
Previously, building a container required a machine where you had root/`sudo` (administrator) access, such as your own computer.
This is no longer the case: Apptainer can build images as a regular user, without any elevated permissions.

To build a container, you first need a definition (def) file. More details on creating a definition file can be found in the Apptainer [Definition Files](https://apptainer.org/docs/user/latest/definition_files.html) documentation, but a simple definition file of a Debian container that installs Python 3 is the following:

```
Bootstrap: docker
From: debian:12

%post
    apt-get update -y
    apt-get install -y python3

%runscript
    python3 "$@"
```

If the above file was named `debian.def`, then an image can be built with:

```bash
module load apptainer
apptainer build debian.sif debian.def
```

This will create an image called `debian.sif` that can be run using the sections below. For example, `apptainer run debian.sif -c "print('Hello')"` will run the `%runscript` section, and `apptainer exec debian.sif python3 --version` will run any command inside the container.

Building an image can be CPU and memory intensive, so please do this on a compute node rather than a head node. For example, from an interactive job:

```bash
srun -p epyc -c 4 --mem=8g --time=1:00:00 --pty bash -l
module load apptainer
apptainer build debian.sif debian.def
```

Or as a batch job:

```bash
sbatch -p epyc -c 4 --mem=8g --time=1:00:00 --wrap="module load apptainer; apptainer build debian.sif debian.def"
```

Some definition files may still require more permissions than a regular user build allows (for example, ones that change file ownership or need to run as the real root user). If a build fails with permission errors, you can try adding the `--fakeroot` option, or contact support for help.

### Interactive Apptainer

When running Apptainer you need to provide the path to an image file.
For example, this would be the most basic way to get a shell within your container:

```bash
module load apptainer
apptainer pull docker://ubuntu:22.04
apptainer shell ubuntu_22.04.sif
cat /etc/os-release  # Inside Container
> PRETTY_NAME="Ubuntu 22.04.5 LTS"
> NAME="Ubuntu"
> VERSION_ID="22.04"
```

To run the CentOS 7 container:

```bash
module load centos
singularity shell $CENTOS7_SING
```

Additionally, there is a special shortcut for the `centos` module that allows us to run the above more simply, as:

```bash
module load centos
centos.sh
```

While running containers on a head node is technically possible, compute resources are still limited. You can use the following commands to run a job on a compute node:

Ubuntu:
```bash
module load apptainer
apptainer pull docker://ubuntu:22.04
srun -p epyc --mem=1g -c 4 --time=2:00:00 --pty apptainer shell ubuntu_22.04.sif
hostname  # Inside container
> r21
cat /etc/os-release  # Inside container
> PRETTY_NAME="Ubuntu 22.04.5 LTS"
> NAME="Ubuntu"
> VERSION_ID="22.04"
```

CentOS 7:
```bash
module load centos
srun -p epyc --mem=1g -c 4 --time=2:00:00 --pty centos.sh
cat /etc/os-release  # Inside container
> PRETTY_NAME="CentOS Linux 7 (Core)"
> NAME="CentOS Linux"
> VERSION_ID="7"
```

### Non-Interactive Apptainer

When running Apptainer non-interactively, the same basic rules apply. We need a path to our image file as well as a command to run.

#### Basics

For example, here is the basic syntax:

```bash
module load apptainer
apptainer exec /path/to/image.sif someCommand
```

Using the Ubuntu image as an example, you can execute an arbitrary command like so:
```bash
module load apptainer
apptainer pull docker://ubuntu:22.04
apptainer exec ubuntu_22.04.sif cat /etc/os-release
```

And using our CentOS 7 image:
```bash
module load centos
singularity exec $CENTOS7_SING cat /etc/redhat-release
```

#### Shortcuts

Using the `centos.sh` shortcut that we provide for CentOS 7:

```bash
module load centos
centos.sh "cat /etc/redhat-release"
```

Here is a more complex example with modules:

```bash
module load centos
centos.sh "module load samtools; samtools --help"
```

#### Jobs
Here is an example job submitted using an Ubuntu container:
```bash
module load apptainer
apptainer pull docker://ubuntu:22.04
sbatch -p epyc --wrap="module load apptainer; apptainer exec ubuntu_22.04.sif cat /etc/os-release; whoami; date"
```

Here is an example submitted as a job using the CentOS 7 container:

```bash
module load centos
sbatch -p epyc --wrap="centos.sh 'module load samtools; samtools --help'"
```

#### Variables

To pass an environment variable into an Apptainer container, add the `APPTAINERENV_` prefix to its name:

```bash
module load apptainer
export APPTAINERENV_SOMETHING='stuff'
apptainer exec ubuntu_22.04.sif bash -c 'echo $SOMETHING'
```

The CentOS 7 container (`centos.sh`) still uses Singularity, so use the `SINGULARITYENV_` prefix instead:

```bash
module load centos
export SINGULARITYENV_SOMETHING='stuff'
centos.sh 'echo $SOMETHING'
```

#### Enable GPUs

First review how to submit a GPU job from [here](/manuals/hpc_cluster/jobs/#gpu-jobs).
Then request an interactive GPU job, or embed one of the following within your submission script.

In order to enable GPUs within your container you need to add the `--nv` option to the `apptainer` command:

```bash
module load apptainer
apptainer exec --nv ubuntu_22.04.sif nvidia-smi
```

When using the `centos` shortcut it is easier to just set the following environment variable, then run `centos.sh` as usual:

```bash
module load centos
export SINGULARITY_NV=1
centos.sh
```

## Apptainer Use Cases

In addition to using Apptainer to run operating system containers (Debian, Ubuntu, CentOS, etc), it can also be used to run certain software on the cluster.

The most prominent example of this is AlphaFold. If you are interested in using AlphaFold on the cluster, see the [AlphaFold Usage on HPCC](https://hpcc.ucr.edu/manuals/hpc_cluster/selected_software/alphafold/) page of our documentation. In addition to AlphaFold, we also offer `freefem` and `prymetime` as containers, available by using `module load apptainer freefem` and `module load apptainer prymetime` respectively, and runnable with `apptainer shell $FREEFEM_SING` and `apptainer shell $PRYMETIME_SING`.
