## ToDo

* Re-write the way custom hosts learn about their IP: it should be read from /tmp/db.topo

* Patch IPNet/TopologyDB so that it keeps track as well of the link properties such as: bandwidth, delay, jitter...

* Extend Fibbing CLI so that we can send flow orchestration commands to the TrafficGenerator host.

* Reorganize configuration variables in modules (look at what is done in FibbingController maybe?)