### Summary
SECC uses models in several different layers. Since a model is used for conducting business logic and actually manipulating data, it makes sense to have a layer of services to perform tasks that transform data. Some examples of what should be classified as a service are classes that perform specific function like sending email or hashing passwords. 

### Usage
A number of services are provided with SECC. To access any of these services you must use their namespace `SECC\Models\Services\NameOfService`. A better way to access SECC services is to use the singleton. In the App container, all services are instantiated when the app loads. All you need to do is use the app container namespace `SECC\App` and call the service using the service method. `App::service('NameOfService')`. This will give you the singleton instance of the service class that you are trying to use.

### Creating New Services
The recommended way to create a new service is to use the LACE interface command `service make:name`. This will create a new service in the `app/models/services` directory with some boiler plate code to get you started as well as add the service to the `app/containers/services.json` file so that it is registered as a singleton in the App container class. Keep in mind since your service is in the services directory and namespace, you may access any service's static methods provided with the framework without using the singleton `App::service('NameOfService')`. The recommended way to access methods in this case is just to use a static call like `NameOfService::nameOfMethod`.

### Deleting Services
The recommended way to delete services is by using the LACE interface command `service delete:name`. This will delete the service file from `app/models/services` as well as remove it from the list of services that are instantiated upon initialization in the `app/containers/services.json` file.