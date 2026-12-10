# Introduction

A `docker-compose.yml` file is provided in the `docker` sub-folder of the project root.
This `docker-compose.yml` file is based upon the upstream 
[Alfresco Content Services Community Deployment](https://github.com/Alfresco/acs-community-deployment) 
`docker-compose.yml` file, but with a few additions. In order to see the distributed nature of 
the caching mechanism in action, a small cluster is started by the `docker-compose.yml`. This means
that two aldica-enabled Alfresco repositories and two aldica-enabled Alfresco Share containers are fired up 
along with a simple Nginx load balancer. 

# Prerequisites
* Docker daemon and client
* Sufficient host memory for the sample cluster (the compose file comments call for on the order of **12 GB** RAM distributed across containers)

# JVM / module requirements

The sample stack must pass the Java module opens and Ignite system properties as described in the [JVM configuration documentation](./Configuration-JVMProperties.md) (in particular the `--add-opens=…` list for Java 11+ and `-DIGNITE_SKIP_CONFIGURATION_CONSISTENCY_CHECK=true`). Treat that document as the canonical reference.

[The compose file](../docker-test/src/test/docker/docker-compose.yaml) under `docker-test` is the most up-to-date sample and already includes those JVM settings. The older sample under `docker/` still reflects the aldica 1.0.x-style configuration and may show outdated JVM flags (for example `--add-exports` and `--illegal-access=permit`); prefer the `docker-test` compose and the JVM configuration documentation when adapting the sample or integrating aldica into another ACS Community Compose project.

When adding aldica to a **single-node** ACS Community deployment (one Repository + one Share) rather than this multi-node sample:

* Follow the Acosix AMP artifact / install-order notes in the project [README](../README.md#dependencies).
* Reduce Repository off-heap storage defaults if the host is memory-constrained — see the [ACS Getting Started page](./GettingStarted-ACS-Scenarios.md).
* Configure Share discovery (`aldica.core.initialMembers`, and typically `aldica.core.local.id` / `aldica.core.local.host`) even for a single Share instance — see the [Share Getting Started page](./GettingStarted-Share-Scenarios.md).

# Installation
Running `docker-compose up -d --build` within the `docker` sub-folder, will:

1. Build and start the two aldica-enabled Alfresco repositories.
1. Build the aldica-enabled Alfresco Share image and start two Share Docker containers.
1. Build and start the Nginx load balancer
1. Start all other Alfresco accessory containers (PostgreSQL, Solr6,...)

Note that this will take quite a while (~1 hour), depending on available CPU and network resources.

For convenience, you could set up DNS entries in the `/etc/hosts` file on your host machine:
```
127.0.0.1   localhost alfresco1 alfresco2 share1 share2 loadbalancer
```

The aldica-enabled Alfresco stack should now be running and available on 
`http://loadbalancer:8080/`. E.g. so if you want to access Share, go to 
`http://loadbalancer:8080/share/page`.
