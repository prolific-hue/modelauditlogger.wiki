# Installation #

_This package publishes a **config/modelauditlogger.php** file. If you already have a file by that name, you must rename or remove it._

_You can install the package via composer_  
`composer require prolific-hue/modelauditlogger`

_Optional: The service provider will automatically get registered. 
Or you may manually add the service provider in your config/app.php file_:  

```
'providers' => [
    // ...
    ProlificHue\ModelAuditLogger\ModelAuditLoggerServiceProvider::class,
];
``` 

Publish **config/modelauditlogger.php** file by using command  `php artisan vendor:publish --provider="ProlificHue\ModelAuditLogger\ModelAuditLoggerServiceProvider" --tag=config`  

If you want to go with Laravel Eloquent ways, you can publish Eloquent Model by using command `php artisan vendor:publish --provider="ProlificHue\ModelAuditLogger\ModelAuditLoggerServiceProvider" --tag=model`.  
The above command will publish _App\AuditTrailLog.php_. You can feel free to move it somewhere you like.  
_Note: Please make sure you have properly changed namespace and **model** value in **modelauditlogger.php**_