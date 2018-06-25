#### `@ServiceGroup(configuration: ServiceGroup)`

The ServiceGroup decorator tells the command-line interface that this is a [servicegroup object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#servicegroup). It will compile the class to a `servicegroups/${servicegroup_name}.cfg` file in the output directory.

##### Parameters

`configuration: ServiceGroup` a JSON object with any of the options in the [servicegroup object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#servicegroup).

> Please note: the `configuration` JSON object on each decorator will be merged with any properties that are specified on the class which is annotated by the decorator.