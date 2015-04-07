# Upgrading from previous versions of Petuum

To be safe, we recommend doing a clean installation of Petuum v1.0, and following the instructions in this guide.

Note that existing Petuum applications have undergone substantial improvements. In particular, the LDA and Matrix Factorization applications have been migrated to our STRADS scheduler platform for higher performance. If you'd like to use the older, Parameter Server-based LDA and MF, you may download Petuum v0.93 [[here|https://github.com/petuum/public/tree/release_0.93]].

# Which Linux distro to use?

Petuum has been tested on **64-bit Ubuntu Desktop 14.04** (available at: http://www.ubuntu.com/download/desktop). The instructions on this guide assume a fresh installation of Ubuntu 14.04.

We have also successfully tested Petuum on some versions of RedHat and CentOS. However, the commands for installing dependencies in this manual are specific to 64-bit Ubuntu Desktop 14.04. They do not apply to RedHat/CentOS; you will need to know the corresponding packages in `yum`.

**Note:** Server versions of Ubuntu may require additional packages above those listed here, depending on your configuration.

# Obtaining Petuum

You can download Petuum as a zip file from GitHub: navigate to https://github.com/petuum/public, and click on the “Download Zip” link on the right (or use `wget` to download it on Linux).

Alternatively, you can install `git` and clone the Petuum repository from GitHub. You will need to set up a GitHub account and upload a public SSH key. Once done, enter the following commands to install `git` and clone the Petuum repository into the current directory:

```
sudo apt-get update
sudo apt-get install git
git clone git@github.com:petuum/public.git
```

# Necessary packages
Petuum requires the following packages:
* `g++` version 4.8 (`clang` is known to work, but we do not officially support it)
* `autoconf` version 2.68
* `git`
* `libtool`
* `uuid-dev` (libuuid)
* `openssh-server`
* `cmake`
* `libopenmpi-dev`
* `openmpi-bin`
* `libssl-dev`
* `libnuma-dev`
* `python-numpy`
* `python-scipy`
* `python-yaml`
* `protobuf-compiler`
* `subversion`

We provide commands for installing these packages on 64-bit Ubuntu Desktop 14.04. We also provide some guidance for Ubuntu 12.04, but do not officially support it.

**Warning:** Some parts of Petuum require openmpi, but are incompatible with mpich2 (e.g. in the Anaconda scientific toolkit for Python). If you have both openmpi and mpich2 installed, make sure `mpirun` points to openmpi's executable.

## Ubuntu 14.04

All packages can be easily installed through `apt-get`:

```
sudo apt-get update
sudo apt-get install g++ autoconf git libtool uuid-dev openssh-server cmake libopenmpi-dev openmpi-bin libssl-dev libnuma-dev python-numpy python-scipy python-yaml protobuf-compiler subversion
```

## Ubuntu 12.04

We do not officially support Ubuntu 12.04, so the following instructions have not been thoroughly tested. In particular, some dependencies may have to be installed from external repositories.

First, follow the above instructions for Ubuntu 14.04. This will install everything except `g++` 4.8, which is not in Ubuntu 12.04's default package repository. You will need to add an external repository to install it:

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-4.8 g++-4.8
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 50
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50
```

This should be all you need to get Petuum running on Ubuntu 12.04.

# Compiling Petuum

You’re now ready to compile Petuum. This requires a working internet connection, as our make system will download additional dependencies. In the Petuum root directory, run

```
make
cd src/strads
make
```

The first make builds the basic Petuum libraries and Parameter Server, and the second make builds the Petuum STRADS scheduler. Both commands will take between 5-30 minutes each, depending on your machine and the speed of your internet connection. We’ll explain how to compile and run Petuum’s built-in apps later in this manual, as well as how to write your own applications.

**Note:** If the build process fails for any reason (e.g. your internet connection goes down while the make system is downloading dependencies), we recommend performing a full-clean of Petuum and all downloaded dependencies. To do so, run the following commands from the Petuum root directory:

```
make distclean
cd src/strads
make distclean
```

and then repeat the make instructions above.

# Very important: Setting up password-less SSH authentication

Petuum uses `ssh` (and `mpirun`, which invokes `ssh`) to coordinate tasks on different machines, **even if you are only using a single machine**. This requires password-less key-based authentication on all machines you are going to use (Petuum will fail if a password prompt appears).

If you don't already have an SSH key, generate one via

```
ssh-keygen
```

You'll then need to add your public key to each machine, by appending your public key file `~/.ssh/id_rsa.pub` to `~/.ssh/authorized_keys` on each machine. If your home directory is on a shared filesystem visible to all machines, then simply run

```
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

If the machines do not have a shared filesystem, you need to upload your public key to each machine, and the append it as described above.

**Note:** Password-less authentication can fail if `~/.ssh/authorized_keys` does not have the correct permissions. To fix this, run `chmod 600 ~/.ssh/authorized_keys`.

# Shared directories

**We highly recommend using Petuum in an cluster environment with a shared filesystem** (e.g. shared home directories). Provided all machines are identically configured and have the necessary packages/libraries, you only need to compile Petuum (and any apps you want to use) once, from one machine. The Petuum ML applications are all designed to work in this environment, as long as the input data and configuration files are also available through the shared filesystem.

If your cluster doesn't have shared directories, some Petuum applications can still work, but we do not officially support this. You'll need to take the following extra steps:

1. **Ensure all machines are identically configured:** they must be running the same Linux distro (with the same machine architecture, e.g. x86_64), and the packages described earlier must be installed on every machine. The machines need not have exactly identical hardware, but the Linux software environment must be the same. **Petuum will fail if you have different versions of `gcc` or the needed software packages across different machines.**
2. You need to copy or `git clone` Petuum onto every machine, **at exactly the same path** (e.g. /home/username/petuum). **You must compile Petuum and the Petuum apps separately on each machine.**
3. When running Petuum apps, the input data and configuration files must be present on every machine, **at exactly the same path.**

# Network ports to open
If you have a firewall, you must open these ports on all machines:
* SSH port: 22
* Petuum Parameter Server apps: port range 9999-10998 (you can change these)
* Petuum STRADS Scheduler apps: port ranges 47000-47999 and 38000-38999

# Cloud compute support
Petuum should run in any Linux-based cloud environment that supports SSH; we recommend using 64-bit Ubuntu 14.04. If you wish to run Petuum on Amazon EC2, we recommend using the official 64-bit Ubuntu 14.04 Amazon Machine Images provided by Canonical: http://cloud-images.ubuntu.com/releases/14.04/release/.

If you're using Red Hat Enterprise Linux or CentOS on Google Compute Engine, you need to turn off the `iptables` firewall (which is on by default), or configure it to allow traffic through ports 9999-10998 (or whatever ports you intend to use). See https://developers.google.com/compute/docs/troubleshooting#knownissues for more info.