# Installation #

_This package publishes a config/modelauditlogger.php file. If you already have a file by that name, you must rename or remove it._

_You can install the package via composer_
`composer require prolific-hue/modelauditlogger`

_Optional: The service provider will automatically get registered. 
Or you may manually add the service provider in your config/app.php file_:

`'providers' => [
    // ...
    ProlificHue\ModelAuditLogger\ModelAuditLoggerServiceProvider::class,
];`

_Add alias of trait in config/app.php file_:
` 'aliases' => [
    // ...
    ProlificHue\ModelAuditLogger\Traits\GenerateUpdateLogs::class,
]`