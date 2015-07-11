# Installing MineCloud

For the installation of MineCloud, there are 2 types of software dependencies: Optional, and Required. The optional requirements are recommended in most cases, and throughout this page I will mention in what situations it is recommended to not use it.

## Dependencies

* Java 8
* Maven 3 (only for compiling)
* Docker (> 1.15, 1.18 recommended)
* MongoDB
* Redis
* NFS (Network file system, optional)
* Linux kernel 4.0.1+ (4.0.1 optional, **can** work with 2.6.32-3.9)

### Installing Dependencies

For the sake of simplicity I will be showing how you can install MineCloud on CentOS 7, Debian (and/or Ubuntu), and ArchLinux (if for whatever reason you're using that). I expect the reader has knowledge of how to operate within their system of choice and basic-intermediate instructions can go without explanation.

### Docker

Installing docker is unbelievably simple, I'll walk you through it now.

**CentOS 7:**

    $ sudo yum update
    $ curl -O -sSL https://get.docker.com/rpm/1.7.0/centos-6/RPMS/x86_64/docker-engine-1.7.0-1.el6.x86_64.rpm
    $ yum localinstall --nogpgcheck docker-engine-1.7.0-1.el6.x86_64.rpm
    $ rm docker-engine-1.7.0-1.el6.x86_64.rpm

This will update your existing packages, download the docker RPM to your current directory, locally install it and lastly remove the RPM as we will not need it anymore.

**Debian:**

First, enable the `jessie-backports` repo (look [here](http://backports.debian.org/Instructions/)). After that, install the docker.io package using APT.

**Ubuntu:**

For Ubuntu, first ensure you have `wget` installed. After that, installing docker is as easy as this:

    $ wget -qO- https://get.docker.com/ | sh

If you're running any version lower than 14.04, see [here](https://docs.docker.com/installation/ubuntulinux/) for special instructions.

**ArchLinux:**

This is very simple as well, all you'll need to do here is install the `docker` package using pacman. Also if you're interested you can find the AUR package [here](https://aur.archlinux.org/packages/docker-git/).

### MongoDB

Refer to the MongoDB documentation for "Install on Linux" [here](http://docs.mongodb.org/manual/administration/install-on-linux/). If you're using ArchLinux, you can find the official package (`mongodb`) [here](https://www.archlinux.org/packages/community/x86_64/mongodb/).

### Redis

If we were to go by Redis documentation, we would have to go through and compile this ourselves. May not be bad for some, but for simplicity I will show you available packages you can use to install redis.

**CentOS 7**:

    # rpm -Uvh http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
    # yum install redis

This will download the epel repos which contain the `redis` package, and install it.

**Debian/Ubuntu**:

    # curl -sSL http://download.redis.io/releases/redis-stable.tar.gz -o /tmp/redis.tar.gz
    # mkdir -p /tmp/redis
    # tar -xzf /tmp/redis.tar.gz -C /tmp/redis --strip-components=1
    # make -C /tmp/redis
    # make -C /tmp/redis install
    # echo -n | /tmp/redis/utils/install_server.sh
    # rm -rf /tmp/redis*
    # sysctl vm.overcommit_memory=1

This will download and compile redis manually, and use their install script.

**ArchLinux**:

You can find the AUR package [here](https://www.archlinux.org/packages/community/x86_64/redis/). I have not tested this myself, however I have heard that the package does not come with a sysctl script. You may have to set that up manually.

### Java 8

Java is used as the runtime environment for MineCloud, you're probably very familiar with it. I will be installing OpenJDK 8, however Oracle JDK 8 will work just fine as well.

**CentOS 7**:

First, search for the OpenJDK package in yum.

    # yum search java | grep openjdk

You will want to find the package that has a name similar to `java-1.8.0-openjdk.x86_64`. After that, install it. Simple as that!

**Debian/Ubuntu**:

Install the `openjdk-8-jdk` package, you can find the details [here](https://packages.debian.org/sid/openjdk-8-jdk), or if you're on Ubuntu [here](https://launchpad.net/ubuntu/+source/openjdk-8).

**Arch Linux**:

Install the `jdk8-openjdk` package, you can find the package details [here](https://www.archlinux.org/packages/extra/x86_64/jdk8-openjdk/).

### NFS Server

If you plan on installing MineCloud on multiple nodes, I would recommend installing an NFS server; it's extremely simple. Otherwise, I would recommend creating the directory `/mnt/minestack` and calling it a day. Before doing any of the steps below, create the directory `/mnt/minestack`. For all export configurations, use the following template:

    /mnt/minecloud     IP_ADDRESS(ro,sync,no_root_squash,no_all_squash)

Replace `IP_ADDRESS` with the address you want the server to listen on (use 0.0.0.0 for all interfaces, other systems must be able to access it).

**CentOS 7**:

    # yum install nfs-utils
    # vi /etc/exports
    # service nfs-server start

This will install the NFS server, open up an editor where you can put in your directories, and start the NFS server.

**Debian/Ubuntu**:

    # apt-get install nfs-kernel-server
    # vi /etc/exports
    # /etc/init.d/nfs-kernel-server reload

**ArchLinux**:

    # pacman -S nfs-utils
    # vi /etc/exports
    # exportfs -rav

## Installing the Controller

Installing the controller is unbelievably simple; you will first need clone the MineCloud repository:

    git clone https://github.com/mkotb/MineCloud/

Enter into the MineCloud repository, and compile the project. You can compile it using this command:

    mvn clean package

The executable will now be located in `controller/target/controller-1.0-SNAPSHOT.jar`, you will first need to execute it for initial setup:

    java -jar controller/target/controller-1.0-SNAPSHOT.jar

Once finished entering in database details, exit the application by pressing CTRL + C. Now, the compiled executable must be placed into `/opt/minecloud/controller/bin/` and be named `controller.jar` for the init.d script to work out of the box. Create those directories and move it accordingly. From there, you can move the init.d script located in `controller/tools/init.d/minecloud-controller` to `/etc/init.d/minecloud-controller`. Once you've done that, you can use the controller as a service.

## Installing the Daemon

Installing the daemon is the same process as the controller except replace "controller" with "daemon"

## Installing MineCloud Plugins

First clone the repository and compile it as mentioned in "Installing the Controller". If you've compiled it before just go into that directory and that will work. Move `bungee/target/bungee-1.0-SNAPSHOT.jar` to `/mnt/minecloud/plugins/minecloud-bungee/latest/minecloud-bungee.jar`, create the missing directories accordingly. Now do that same step however replace "bungee" with "bukkit".

## Installing the CLI

Installing the command line interface is easy; clone the repository and compile it as mentioned in "Installing the Controller". If you've compiled it before just go into that directory and that will work. From there, move `cli/target/cli-1.0-SNAPSHOT.jar` to `/opt/minecloud/cli/bin/cli.jar`; create the missing directories accordingly. You then want to create a new file called `/usr/bin/minecloud-cli` and put `java -jar /opt/minecloud/cli/bin/cli.jar` in it. Lastly, make `/usr/bin/minecloud-cli` executable. You can then access the CLI through running `minecloud-cli`.

## Installing the docker images

The docker images is the specifications for docker, to install them it's fairly simple. Clone the repository as mentioned above, and go into the docker folder. From there, run these 2 commands:

    # docker build -t minecloud/bungee bungee/
    # docker build -t minecloud/server server/

These builds and installs the images. Don't worry, it may take a while depending on your internet speed.