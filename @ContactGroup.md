#### `@ContactGroup(configuration: ContactGroup)`

The ContactGroup decorator tells the command-line interface that this is a [ContactGroup object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#contactgroup). It will compile the class to a `contactgroups/${contactgroup_name}.cfg` file in the output directory. 

##### Parameters

`configuration: ContactGroup` a JSON object with any of the options in the [contactgroup object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#contactgroup).

> Please note: the `configuration` JSON object on each decorator will be merged with any properties that are specified on the class which is annotated by the decorator.