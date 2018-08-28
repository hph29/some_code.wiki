## Docker

1. Docker provides the ability to package and run an application in a loosely isolated environment called a container. 
2. The isolation and security allow you to run many containers simultaneously on a given host. 
3. Containers are lightweight because they don’t need the extra load of a hypervisor, but run directly within the host machine’s kernel. 
4. Docker provides tooling and a platform to manage the lifecycle of your containers:
  - Develop your application and its supporting components using containers.
  - The container becomes the unit for distributing and testing your application.
  - When you’re ready, deploy your application into your production environment, as a container or an orchestrated service. This works the same whether your production environment is a local data center, a cloud provider, or a hybrid of the two.
5. What can docker do?
  - Fast, consistent delivery of your applications
  - Responsive deployment and scaling
  - Running more workloads on the same hardware
6. Docker uses a **client-server** architecture. The Docker client talks to the Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers. The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface.
![](https://docs.docker.com/engine/images/architecture.svg)
7. _container_ is a runnable instance of _image_
8. ```$ docker run -i -t ubuntu /bin/bash``` 
  - If you do not have the ubuntu image locally, Docker pulls it from your configured registry, as though you had run docker pull ubuntu manually.
  - Docker creates a new container, as though you had run a docker container create command manually.
  - Docker allocates a read-write filesystem to the container, as its final layer. This allows a running container to create or modify files and directories in its local filesystem.
  - Docker creates a network interface to connect the container to the default network, since you did not specify any networking options. This includes assigning an IP address to the container. By default, containers can connect to external networks using the host machine’s network connection.
  - Docker starts the container and executes /bin/bash. Because the container is running interactively and attached to your terminal (due to the -i and -t flags), you can provide input using your keyboard while the output is logged to your terminal.
  - When you type exit to terminate the /bin/bash command, the container stops but is not removed. You can start it again or remove it.
9. Docker is written in Go and takes advantage of several features of the Linux kernel to deliver its functionality.
10. Namespaces: Docker uses a technology called namespaces to provide the isolated workspace called the container.
 - The _pid_ namespace: Process isolation (PID: Process ID).
 - The _net_ namespace: Managing network interfaces (NET: Networking).
 - The _ipc_ namespace: Managing access to IPC resources (IPC: InterProcess Communication).
 - The _mnt_ namespace: Managing filesystem mount points (MNT: Mount).
 - The _uts_ namespace: Isolating kernel and version identifiers. (UTS: Unix Timesharing System).
11. Docker Engine on Linux also relies on another technology called **control groups** (cgroups). A cgroup limits an application to a specific set of resources. Control groups allow Docker Engine to share available hardware resources to containers and optionally enforce limits and constraints. For example, you can limit the memory available to a specific container.
12. **Union file systems**, or UnionFS, are file systems that operate by creating layers, making them very lightweight and fast. Docker Engine uses UnionFS to provide the building blocks for containers. Docker Engine can use multiple UnionFS variants, including AUFS, btrfs, vfs, and DeviceMapper.
13. Docker Engine combines the namespaces, control groups, and UnionFS into a wrapper called a **container format**. The default container format is libcontainer. In the future, Docker may support other container formats by integrating with technologies such as BSD Jails or Solaris Zones.




## Docker-engine
- Docker Engine is a client-server application with these major components:
  - A server which is a type of long-running program called a daemon process (the dockerd command).
  - A REST API which specifies interfaces that programs can use to talk to the daemon and instruct it what to do.
  - A command line interface (CLI) client (the docker command).

## Docker-component
- Docker-daemon


