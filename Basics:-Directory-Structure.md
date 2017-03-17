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

| routing.yml |
| ------ |
| Controllers |

| services.yml |
| ------ |
| Services |

| parameters.yml |
| ------ |
| Global Parameters |