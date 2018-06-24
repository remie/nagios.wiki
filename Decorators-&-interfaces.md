Decorators are an experimental feature of TypeScript (as per [the docs](http://www.typescriptlang.org/docs/handbook/decorators.html)). The following list of decorates are all used to annotate a Class object. They will instruct the compiler that it is an Nagios object definition which should be processed.

In addition, you can pass a JSON object to the constructor with the object definition properties that are listed in the [Nagios documentation](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html). Interfaces with all available object definition fields are used for code completion in TypeScript enabled IDE's. 

A good example of a class annotator is:

```typescript
@Host({
  host_name: 'localhost',
  address: '127.0.0.1',
  check_interval: 5,
  retry_interval: 1,
  max_check_attempts: 5,
  check_period: '24x7',
  process_perf_data: false,
  retain_nonstatus_information: false,
  notification_interval: 0,
  notification_period: '24x7',
  notification_options: 'd,u,r'
})
export class Localhost extends HostObj {}
```

Here you will see many host object definition fields set to the class by the JSON object passed to the decorator. For more examples of decorators, check out [the example project `src` folder](https://github.com/remie/nagios/tree/master/example/src).

## Class decorators

`@Nagios(configuration: Nagios, cgi?: Cgi, resource?: Resource)`
Tells the command-line interface that this is the entry point for the Nagios configuration. It will compile the class to a `nagios.cfg` file in the output directory. 

If provided, the `cgi` and `resources` parameters will result in a `cgi.cfg` and `resources.cfg` file to be placed in the output directory. The `resources.cfg` file will be referenced from the `resource_file` main configuration file option.

*Parameters*
_configuration_: a JSON object with any of the options in the [main configuration file](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/configmain.html).
_cgi_: a JSON object with any of the options in the [CGI file](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/configcgi.html) (optional)
resources_: a JSON object with that can be used to specify $USERn$ macro definitions. It is highly recommended to use environment variables to protect sensitive information (you can use `process.env` in the JSON object) (optional)

Please note that the `configuration` JSON object will be merged with any properties that are specified on the class which is annotated by this decorator.

`@Contact(configuration: Contact)`

`@ContactGroup(configuration: ContactGroup)`

`@Host(configuration: Host)`

`@HostGroup(configuration: HostGroup)`

`@Service(configuration: Service)`

`@ServiceGroup(configuration: ServiceGroup)`

`@Include(ref: NagiosObj|InheritableNagiosObj)`

`@Use(parent: InheritableNagiosObj, configuration: ObjectDefinition = {})`
