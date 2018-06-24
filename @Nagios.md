#### `@Nagios(configuration: Nagios, cgi?: Cgi, resource?: Resource)`

The Nagios decorator tells the command-line interface that this is the entry point for the Nagios configuration. It will compile the class to a `nagios.cfg` file in the output directory. 

If provided, the `cgi` and `resources` parameters will result in a `cgi.cfg` and `resources.cfg` file to be placed in the output directory. The `resources.cfg` file will be referenced from the `resource_file` main configuration file option.

##### Parameters

`configuration: Nagios` a JSON object with any of the options in the [main configuration file](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/configmain.html).

`cgi?: Cgi` a JSON object with any of the options in the [CGI file](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/configcgi.html) (optional)

`resource?: Resource` a JSON object with that can be used to specify $USERn$ macro definitions. It is highly recommended to use environment variables to protect sensitive information (you can use `process.env` in the JSON object) (optional)

> Please note: the `configuration` JSON object on each decorator will be merged with any properties that are specified on the class which is annotated by the decorator.