#### `@Host(configuration: Host)`

The Host decorator tells the command-line interface that this is a [host object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#host). It will compile the class to a `hosts/${host_name}.cfg` file in the output directory.

##### Parameters

`configuration: Host` a JSON object with any of the options in the [host object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#host).
