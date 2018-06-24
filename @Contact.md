#### `@Contact(configuration: Contact)`

The Contact decorator tells the command-line interface that this is a [Contact object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#contact). It will compile the class to a `contacts/${contact_name}.cfg` file in the output directory. 

##### Parameters

`configuration: Contact` a JSON object with any of the options in the [contact object definition](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html#contact).

> Please note: the `configuration` JSON object on each decorator will be merged with any properties that are specified on the class which is annotated by the decorator.