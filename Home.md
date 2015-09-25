In this __performance-testing__ project we will try to analyse how well the Docker-based Packet Tracer solution proposed in [PTAnywhere](https://github.com/PTAnywhere) can scale.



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
 * Memory
  * [Measuring memory usage in Linux](http://elinux.org/Runtime_Memory_Measurement)
  * [How is memory usage reported in Linux?](http://serverfault.com/questions/48582/how-is-memory-usage-reported-in-linux): virtual size (VIRT), resident size (RSS) & shared size (SHR).
  * [Why ps is "wrong"?](http://stackoverflow.com/questions/131303/how-to-measure-actual-memory-usage-of-an-application-or-process)
  * [Correctly determining memory usage in Linux](http://unix.stackexchange.com/questions/34795/correctly-determining-memory-usage-in-linux)
 * CPU
  * [CPU usage as percentage in Docker](http://stackoverflow.com/questions/30271942/get-docker-container-cpu-usage-as-percentage)
 * [Disk](https://github.com/PTAnywhere/performance-testing/issues/2)