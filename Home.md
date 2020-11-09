## 

You can either return an object or json string.    
```php
// JSON String
MonitoringTools::provideHealthCheckAsJson();

// Object
MonitoringTools::provideHealthCheckAsObject();
```

## Automatic Detection of the applications environment

With the following line you can let the monitoring tools automatically scan the environment.

```php
MonitoringTools::provideHealthCheckAsJson();
```
Which environment variables are checked can be found in the constant of the `EnvironmentDetector` class.
Priority of the automatic detection currently is

    APP_ENV > SYMFONY_ENV > APPLICATION_ENV


## Override the environment from within the application

If you want to ensure providing the correct environment from the application kernel,    
then you can create your own request.    
With this you are overriding the automatic detection mechanism.

```php
$healthCheckRequest = new Dennzo\Monitoring\Model\HealthCheckRequest();

$healthCheckRequest
    ->setEnvironment($kernel->getEnvironment());

MonitoringTools::provideHealthCheckAsJson($healthCheckRequest);
```

## Using a custom environment variable
In some cases you would like to use a custom environment variable.    
For example your environment information is stored in the variable `FOO=PROD`.    
The automatic mechanism does not know this variable.    

Just use the setter `setEnvironmentVariableName` and it will automatically check the variable in the environment.

```php
$healthCheckRequest = new Dennzo\Monitoring\Model\HealthCheckRequest();

$healthCheckRequest
   ->setEnvironmentVariableName('FOO');

MonitoringTools::provideHealthCheckAsJson($healthCheckRequest);
```