#### `@HostGroup(configuration: HostGroup)`

The HostGroup decorator tells the command-line interface that this is a [hostgroup object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#hostgroup). It will compile the class to a `hostgroups/${hostgroup_name}.cfg` file in the output directory.

##### Parameters

`configuration: HostGroup` a JSON object with any of the options in the [hostgroup object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#hostgroup).

> Please note: the `configuration` JSON object on each decorator will be merged with any properties that are specified on the class which is annotated by the decorator.