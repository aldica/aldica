# Introduction

This project provides two Docker Compose samples that start a small multi-node cluster (two aldica-enabled Alfresco Repository instances and two aldica-enabled Alfresco Share instances) so the distributed caching / data grid behaviour can be observed:

* **Preferred (aldica 1.1.x JVM flags):** [`docker-test/src/test/docker/docker-compose.yaml`](../docker-test/src/test/docker/docker-compose.yaml) — the most up-to-date sample. It is driven by the project's Maven `docker-test` module (image tags and host ports come from the build). It does **not** include an Nginx load balancer; Repository and Share ports are published individually, and each Share / Solr instance is typically pinned to a specific Repository hostname in that file.
* **Legacy (aldica 1.0.x-style):** [`docker/docker-compose.yml`](../docker/docker-compose.yml) — based upon the upstream [Alfresco Content Services Community Deployment](https://github.com/Alfresco/acs-community-deployment) compose file, with an Nginx load balancer in front of Repository and Share. Prefer this layout when you need sticky Share sessions and a single public URL, but **adapt the JVM options** from the 1.1.x documentation (see below) rather than copying the outdated `--add-exports` / `--illegal-access=permit` flags still present in that sample.

When integrating aldica into another ACS Community Compose project, treat [`Configuration-JVMProperties.md`](./Configuration-JVMProperties.md) as the canonical JVM reference and use `docker-test` as the structural reference for 1.1.x properties (`--add-opens`, Ignite system properties, reduced storage region sizes, Share `initialMembers`).

# Prerequisites
* Docker daemon and client
* Sufficient host memory for the sample cluster (the `docker/` compose comments call for on the order of **12 GB** RAM distributed across containers; `docker-test` similarly expects a multi-gigabyte host)

# JVM / module requirements

The sample stack must pass the Java module opens and Ignite system properties as described in the [JVM configuration documentation](./Configuration-JVMProperties.md) (in particular the `--add-opens=…` list for Java 11+ and `-DIGNITE_SKIP_CONFIGURATION_CONSISTENCY_CHECK=true`). Treat that document as the canonical reference.

[The compose file](../docker-test/src/test/docker/docker-compose.yaml) under `docker-test` already includes those JVM settings. The older sample under `docker/` still reflects the aldica 1.0.x-style configuration and may show outdated JVM flags (for example `--add-exports` and `--illegal-access=permit`); prefer the `docker-test` compose and the JVM configuration documentation when adapting the sample or integrating aldica into another ACS Community Compose project.

When adding aldica to a **single-node** ACS Community deployment (one Repository + one Share) rather than this multi-node sample:

* Follow the Acosix AMP artifact / install-order notes in the project [README](../README.md#dependencies).
* Reduce Repository off-heap storage defaults if the host is memory-constrained — see the [ACS Getting Started page](./GettingStarted-ACS-Scenarios.md).
* Configure Share discovery (`aldica.core.initialMembers`, and typically `aldica.core.local.id` / `aldica.core.local.host`) even for a single Share instance — see the [Share Getting Started page](./GettingStarted-Share-Scenarios.md).

# Installation (preferred: `docker-test`)

From a clone of this repository, build the project (see [Build](./Build.md)) so the `docker-test` module can materialise images and substitute compose placeholders, then start the stack with the compose file under `docker-test/src/test/docker/` (for example via the module's Docker / Failsafe lifecycle, or `docker compose -f docker-test/src/test/docker/docker-compose.yaml up -d` after a successful build that has expanded the file).

That will:

1. Build and start the two aldica-enabled Alfresco repositories.
1. Build the aldica-enabled Alfresco Share image and start two Share Docker containers.
1. Start accessory containers (PostgreSQL, Solr, Transform, companion applications as defined in that compose file).

Host ports and service names are defined by the Maven properties / generated compose (typically `repository-1` / `repository-2` and `share-1` / `share-2`). There is no single `loadbalancer` hostname in this sample — open the published Share / Repository ports from the compose (or Failsafe) output.

Note that the first build / pull can take quite a while, depending on available CPU and network resources.

# Installation (legacy: `docker/` with Nginx)

Running `docker compose up -d --build` within the `docker` sub-folder will:

1. Build and start the two aldica-enabled Alfresco repositories.
1. Build the aldica-enabled Alfresco Share image and start two Share Docker containers.
1. Build and start the Nginx load balancer.
1. Start all other Alfresco accessory containers (PostgreSQL, Solr6, …).

Before relying on this sample on a current JDK / aldica 1.1.x line, replace its JVM flags with the list from [Configuration-JVMProperties.md](./Configuration-JVMProperties.md) and use the correct Acosix AMP artifacts from the [README](../README.md#dependencies).

For convenience, you could set up DNS entries in the `/etc/hosts` file on your host machine:
```
127.0.0.1   localhost alfresco1 alfresco2 share1 share2 loadbalancer
```

The stack should then be available on `http://loadbalancer:8080/` (for example Share at `http://loadbalancer:8080/share/page`). See [Share load balancing](./GettingStarted-Share-Scenarios.md#load-balancing) for sticky-session requirements when multiple Share instances sit behind Nginx.
