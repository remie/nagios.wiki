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

[@Nagios](http://github.com/remie/nagios/wiki/@Nagios)

### `@Contact(configuration: Contact)`

The Contact decorator tells the command-line interface that this is a [Contact object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#contact). It will compile the class to a `contacts/${contact_name}.cfg` file in the output directory. 

**`configuration: Contact`** a JSON object with any of the options in the [contact object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#contact).

### `@ContactGroup(configuration: ContactGroup)`

The ContactGroup decorator tells the command-line interface that this is a [ContactGroup object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#contactgroup). It will compile the class to a `contactgroups/${contactgroup_name}.cfg` file in the output directory. 

**`configuration: ContactGroup`** a JSON object with any of the options in the [contactgroup object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#contactgroup).

### `@Host(configuration: Host)`

The Host decorator tells the command-line interface that this is a [host object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#host). It will compile the class to a `hosts/${host_name}.cfg` file in the output directory.

**`configuration: Host`** a JSON object with any of the options in the [host object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#host).

#### @HostGroup(configuration: HostGroup)

#### @Service(configuration: Service)

#### @ServiceGroup(configuration: ServiceGroup)

#### @Include(ref: NagiosObj|InheritableNagiosObj)

#### @Use(parent: InheritableNagiosObj, configuration: ObjectDefinition = {})

> Please note: the `configuration` JSON object on each decorator will be merged with any properties that are specified on the class which is annotated by the decorator.