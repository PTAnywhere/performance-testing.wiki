This project analyses how well the Docker-based Packet Tracer solution proposed in [PTAnywhere](https://github.com/PTAnywhere) can scale.

# Results

The results will be published in [this website](http://ptanywhere.github.io/performance-testing/).
It will be updated as soon as we obtain new results.

# External (useful) references
About the [Docker remote API](https://docs.docker.com/reference/api/docker_remote_api/):
  * [Python library](https://github.com/docker/docker-py)
  * [Configure Docker to allow remote access](https://coreos.com/os/docs/latest/customizing-docker.html)
  * [Alternative configuration](https://docs.docker.com/articles/configuring/) (or check this _/usr/lib/systemd/system/docker.service_)

How to __take measures__ in/about Docker?
 * The [stats command](https://docs.docker.com/reference/api/docker_remote_api_v1.19/#get-container-stats-based-on-resource-usage) might be particularly useful.
 * [Browser benchmarking which could be used as reference](http://www.xataka.com/aplicaciones/asi-esta-la-lucha-por-ser-el-navegador-mas-rapido-y-ligero-en-tu-escritorio)
 * [Monitoring alternatives for Docker](http://rancher.com/comparing-monitoring-options-for-docker-deployments/)
 * Networking
  * [On the delay added by Docker in networking](http://stackoverflow.com/questions/21889053/what-is-the-runtime-performance-cost-of-a-docker-container)
 * [Memory](https://github.com/PTAnywhere/performance-testing/issues/4)
 * [Disk](https://github.com/PTAnywhere/performance-testing/issues/2)
 * [CPU](https://github.com/PTAnywhere/performance-testing/issues/9)