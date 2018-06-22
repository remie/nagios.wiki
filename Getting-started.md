## Prerequisites

In order to start creating your Nagios configuration using TypeScript, you will need to install the following prerequisites:

- NodeJS 6.4+
- Docker

## Installation

The best way to start is to install the NPM package globally:

```
npm install -g @remie/nagios-cli
```

Afterwards, create a new folder in your workspace (e.g. `~/my-nagios-project/`) and type:

```
cd ~/my-nagios-project
nagios-cli init
```

This will copy an example project which you can use to start creating your own Nagios configuration with hosts, host groups and services. 

If you run `npm start` you will be able to see the outcome of the example project. It will start Nagios which will be accessible from `http://localhost:8000/nagios` with default username `nagiosadmin` and password `nagiosadmin`.

If you want to start creating your own object definitions, look at the [Decorators & Interfaces](https://github.com/remie/nagios/wiki/Decorators-&-interfaces) and [Object classes](https://github.com/remie/nagios/wiki/Object-classes) pages.