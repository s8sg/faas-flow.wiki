

#### 1. Error: `workflow_name` must be provided
faas-flow function forwards the asynchronous request to itself through the gateway. In order to do that the it need to know the name of itself. This is done by setting the `workflow_name` in the environment.
```
environment:
    gateway: "gateway:8080"
    workflow_name: "<function-name>"
```