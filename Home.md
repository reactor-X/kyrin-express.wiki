# Kyrin-Express
The aim of the project is to automate boilerplate procedures associated with setting up an express application. It solves the problem of structuring node code, without enforcing harsher 'write that code here only' approach. Apart from directory structure required to load the container, developers are free to write and include modules as they see fit.

### A typical kyrin-express project directory structure

```
kyrin-express
└───boot
│   └───www
│       │   www.ts   
│   
└───config
        │   config-dev.yml
        │   config-prod.yml
        │   services.yml
        │   routing.yml
        |   parameters.yml
└───env
        | kyrin-ecosystem.config.json
└───kyrin (contains the framework)
└───src
    └───controllers
        │   ...
    └───model
        │   ...
    └───services
        │   ...
    └───views
          │   ...
└───var
    └───log
        └───dev
        └───prod

│   kyrin.ts
│   package.json    
│   tsconfig.json
```

### Kyrin has a number of configuration files for different components stored in the config directory.

| [config.yml] |
| ------ |
| Application Name|
| Logger|
| Connections|
| Static Paths (Alias)|
| Express Middlewares|

| [routing.yml] |
| ------ |
| Controllers |

| [services.yml] |
| ------ |
| Services |

| [parameters.yml] |
| ------ |
| Global Parameters |

Click on one of the links on the right to explore more.

[config.yml]: <https://github.com/reactor-X/kyrin-express/wiki/Configuration:-config.yml>
[routing.yml]: <https://github.com/reactor-X/kyrin-express/wiki/Configuration:-routing.yml>
[services.yml]: <https://github.com/reactor-X/kyrin-express/wiki/Configuration:-services.yml>
[parameters.yml]: <https://github.com/reactor-X/kyrin-express/wiki/Configuration:-parameters.yml>