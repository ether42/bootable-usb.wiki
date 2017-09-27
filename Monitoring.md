#### Setup

```shell
apt-get install collectd-core --no-install-recommends
```

#### collectd

The [collectd.conf(5)](https://collectd.org/documentation/manpages/collectd.conf.5.shtml) manual page lists configuration settings for each of the builtin plugins. The [wiki](https://collectd.org/wiki/index.php/Table_of_Plugins) may also be of interest.

A bare bones collectd configuration would be:
```
FQDNLookup true
TypesDB "/usr/share/collectd/types.db"
Interval 10

LoadPlugin syslog
<Plugin syslog>
  LogLevel info
</Plugin>

<Include "/etc/collectd/collectd.conf.d">
  Filter "*.conf"
</Include>
EOF
```

The `TypesDB` definitions are required for proper execution and in case of custom plugins more may be needed (unless the plugin only output `gauge` [types](https://collectd.org/wiki/index.php/Naming_schema)).

Some noteworthy plugins are:
 - [aggregation](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_aggregation) when only high level statistics from multiple subsystems are required (for example with CPUs)
 - [cpu](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_cpu) for CPU usage
 - [df](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_df) for remaining space
 - [exec](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_exec) for easy extensibility
 - [interface](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_interface) for interfaces statistics
 - [load](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_load) to retrieve system load
 - [memory](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_memory) for memory usage
 - [processes](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_processes) for monitoring particular processes
 - [python](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_python) when exec is not enough
 - [sensors](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_sensors) for temperature information
 - [smart](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_smart) depending on the disks (smartctl may give better information sometimes)
 - [swap](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_swap) for swap usage (similarly to the memory plugin)
 - [uuid](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_uuid) for unique hostnames (when hostname is unreliable and aggregating multiple collectd instances' metrics)

The [disk](https://collectd.org/documentation/manpages/collectd.conf.5.shtml#plugin_disk) plugin should be replaced by an iostat (with options like `dmNxy`) plugin to get more insight.

The [uptime](https://collectd.org/wiki/index.php/Plugin:Uptime), while limited, may be interesting to highlight unexpected reboots.
