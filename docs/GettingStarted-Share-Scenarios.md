# Getting Started: Alfresco Share Configuration Scenarios

The configuration for Alfresco Share uses the non-standard configuration file `share-global.properties` provided by the Acosix Utility module. This configuration file can be placed in the `&lt;tomcatPath&gt;/shared/classes/` directory just like the `alfresco-global.properties` file for Alfresco Content Services, or any other path that may have been added to the Share web application's classpath root.

## Trivial: running on a single node

In the simplest deployment scenario, this module is only installed on a single Alfresco Share instance. Unlike Alfresco Content Services, Share cannot use database-backed automatic member registration: its Apache Ignite discovery IP finder is configured as non-shared. With current Ignite versions bundled in this module line, an empty `aldica.core.initialMembers` list causes startup to fail (for example with `Non-shared IP finder must have IP addresses specified in TcpDiscoveryIpFinder.getRegisteredAddresses()`).

Even for a single Share instance, set `aldica.core.initialMembers` so that it includes at least that instance (for example the container / host name used for discovery, such as `share`). In Docker or other environments where the resolved network identity should be stable, also set `aldica.core.local.id` and `aldica.core.local.host` (and `aldica.core.public.host` when address translation applies). The project's [compose file](../docker-test/src/test/docker/docker-compose.yaml) already configures these properties for the Share services.

The following high-level configuration parameters in share-global.properties may still be of interest:

- `aldica.core.enabled`: true/false configuration to globally control the activation of this module's features - defaults to true
- `aldica.core.initialMembers`: comma-separated list of discovery addresses; **required** so the non-shared IP finder has at least one registered address (include the local Share node itself in a single-node setup)
- `aldica.core.local.id` / `aldica.core.local.host`: optional but recommended in containerised deployments for a stable grid member identity
- `aldica.core.storage.defaultStorageRegion.initialSize`: the amount of off-heap memory to pre-allocate for storage (caches) - defaults to 30 MiB (`31457280`; see [Share Configuration Reference](./Configuration-ShareReference.md))
- `aldica.core.storage.defaultStorageRegion.maxSize`: the limit to the amount of off-heap memory allowed to be used for storage (caches) - defaults to 128 MiB

**Note**: The Share extension of this project does not provide any alternative caching implementation for Alfresco Share / Alfresco Surf. In the trivial deployment scenario, there will be no functional difference from default Alfresco Share beyond starting the internal data grid (once discovery is configured as above).

## Simple: grid with explicitly configured initial members

In contrast to Alfresco Content Services, the extension to Alfresco Share of this project cannot provide automatic registration and discovery capabilities since multiple Alfresco Share instances cannot rely on any shared infrastructure for state management, except for Alfresco Content Services, which may not always be available or consistent. As such, running multiple Alfresco Share instances in a grid requires the explicit configuration of "initial members" which should be contacted to join a potentially already existing grid. This can be accomplished by using the parameter `aldica.core.initialMembers` in share-global.properties (an identical option exists also for Alfresco Content Services, but is rarely relevant and acts solely as a backup). This parameter supports a comma-separated list of addresses, where each individual address can be:

- a simple IP address or host name
- an IP address or host name, and port for Apache Ignite discovery handling
- an IP address or host name, and port range for Apache Ignite discovery handling, e.g. 5.5.5.5:47110..47115

If no port / port range is provided in an individual value of the initial members list, then the configured TCP port for Apache Ignite handling discovery of this Alfresco Share instance (`aldica.core.local.disco.port`) is also assumed to be used for the other instance.

The following configuration parameters in share-global.properties concern other key options, which should be considered: 

- `aldica.core.enabled`: true/false configuration (default: true) to globally control the activation of this module's features - defaults to true
- `aldica.core.name`: the name of the data grid to establish / connect to, which can be used to ensure instances only join the "right" grid - defaults to 'shareGrid'
- `aldica.core.login`: the login name required / used to connect to the data grid, which can be used to ensure instances only join the "right" grid - defaults to 'share'
- `aldica.core.password`: the login password required / used to connect to the data grid, which can be used to ensure instances only join the "right" grid - defaults to 'shareGrid-dev'
- `aldica.core.local.id`: a stable / consistent ID for the specific Alfresco Share instance, which can help various grid / node failure resolutions on the communication layer - has no fixed default value and will dynamically construct an ID based on network addresses and the bound port, unless an explicit ID is set

## Advanced: running with network address translation (NAT) / in a containerised environment

The relevant conditions and configuration options for this deployment scenario are nearly identical to the same scenario for Alfresco Content Services. Please refer to that section above for details.
The following configuration parameters have different default values in Alfresco Share:

- `aldica.core.local.comm.port`: 47130 (vs. 47100 in Alfresco Content Services)
- `aldica.core.local.disco.port`: 47140 (vs. 47110 in Alfresco Content Services)
- `aldica.core.local.time.port`: 47150 (vs. 47120 in Alfresco Content Services)

## Load Balancing

In environments where two or more instances of Share are running, it is _required_ to use
sticky sessions in the load balancer running in front of Share. Session stickyness will ensure
that all requests to Share endpoints will be routed to the same instance of Share (for a given
session) running behind the load balancer. This can for example be accomplished as described
below for Apache or Nginx, respectively.

For Repository high availability, point Share (and ideally Solr tracking) at the **load balancer** in front of the Repository tier rather than pinning each Share / Solr instance to a single Repository hostname. The preferred [`docker-test`](../docker-test/src/test/docker/docker-compose.yaml) sample currently pins `REPO_HOST` / `SOLR_ALFRESCO_HOST` to `repository-1` for simplicity and does **not** ship Nginx; the legacy [`docker/`](../docker/docker-compose.yml) sample shows Share talking to `loadbalancer` with sticky Share upstreams. When the public HTTP listener blocks Solr tracking APIs (common ACS Community Nginx templates use `return 403` on `/…/service/api/solr/…`), expose an **internal** listener or upstream path without those blocks for Search Services, or Solr tracking will fail even though the UI works.

### Apache

Create a VirtualHost file, e.g. `/etc/apache2/sites-available/lb_sticky.conf` similar the one
shown below (adjusted with appropriate values as needed):

```
<VirtualHost *:80>

    ServerName <load balancer hostname>

    ProxyRequests off

    Header add Set-Cookie "ROUTEID=.%{BALANCER_WORKER_ROUTE}e; path=/" env=BALANCER_ROUTE_CHANGED
    <Proxy "balancer://mycluster">
        BalancerMember "http://<share1 hostname>:8080" route=1
        BalancerMember "http://<share2 hostname>:8080" route=2
        
        ProxySet stickysession=ROUTEID
    </Proxy>

    ProxyPass        "/" "balancer://mycluster/"
    ProxyPassReverse "/" "balancer://mycluster/"

</VirtualHost>
```

### Nginx

An Nginx sticky-session example lives in the [nginx.conf](../docker/nginx.conf) used by the legacy [docker/docker-compose.yml](../docker/docker-compose.yml). The preferred [`docker-test`](../docker-test/src/test/docker/docker-compose.yaml) sample does not include Nginx; use the snippet below (or Apache) when you add a load balancer in front of multiple Share instances. Stickyness is enforced by `hash $remote_addr consistent;` in the Share upstream:
```
...
http {

    ...

    upstream share {
        hash $remote_addr consistent;
        server share1:8080;
        server share2:8080;
    }

    ...

}
```
