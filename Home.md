<p align="center"><img src="https://github.com/sonata-nfv/son-monitor/wiki/images/sonata-5gtango-logo-500px.png" /></p>

# 5GTANGO/SONATA Monitoring Infrastructure
<p align="justify">One of the important issues to be addressed in this new era of 5G service management is related to network and service monitoring, demanding for the collection and processing of network, computation and storage resources involved in the lifecycle management of 5G services. So, it is important to collect monitoring data from as many as possible sources. In the implemented framework, there are two different types of infrastructure sources for collecting data: 

 * NFVI based exporter which collects data from [[Virtual Machines|VM monitoring]] (VMs) hosting VNFs based on 
   services/tools provided by NFVIs (ex. ceilometer)
 * SDN controller exporter which collects data from [[ODL|ODL monitoring]] to collect data from its performance  