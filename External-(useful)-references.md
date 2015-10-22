 * [Dockerfile optimization](http://blog.tutum.co/2014/10/22/how-to-optimize-your-dockerfile/)

About the [Docker remote API](https://docs.docker.com/reference/api/docker_remote_api/):
  * [Python library](https://github.com/docker/docker-py)
  * [Configure Docker to allow remote access](https://coreos.com/os/docs/latest/customizing-docker.html)
  * [Alternative configuration](https://docs.docker.com/articles/configuring/) (or check this _/usr/lib/systemd/system/docker.service_)

How to __take measures__ in/about Docker?
 * [Runtime metrics (by Docker)](https://docs.docker.com/articles/runmetrics/)
 * The [stats command](https://docs.docker.com/reference/api/docker_remote_api_v1.19/#get-container-stats-based-on-resource-usage) might be particularly useful.
 * [Stats can be cpu intensive for monitoring](http://blog.scalingo.com/post/117535770018/docker-containers-monitoring) (an ongoing monitoring solution: [Adarock](https://github.com/Scalingo/acadock-monitoring))
 * [Browser benchmarking which could be used as reference](http://www.xataka.com/aplicaciones/asi-esta-la-lucha-por-ser-el-navegador-mas-rapido-y-ligero-en-tu-escritorio)
 * [Monitoring alternatives for Docker](http://rancher.com/comparing-monitoring-options-for-docker-deployments/)
 * Networking
  * [On the delay added by Docker in networking](http://stackoverflow.com/questions/21889053/what-is-the-runtime-performance-cost-of-a-docker-container)
 * [Memory](https://github.com/PTAnywhere/performance-testing/issues/4)
 * [Disk](https://github.com/PTAnywhere/performance-testing/issues/2)
 * [CPU](https://github.com/PTAnywhere/performance-testing/issues/9)