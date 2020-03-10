# Configuaration #  

After successfully completed installation process, you can find _modelauditlogger.php_ file in _config_ folder.

**default**  
Set the default driver either file or database.

### File driver setup
**drivers.file.disk**  
Set the filesystem driver of laravel, However you can keep it as null to take default filesystem driver.

**drivers.file.path**  
It is used to store generated log file in that path.

**drivers.file.archive_path**  
It is used to store archived log file in that path.


### Database driver setup
**drivers.database.connection**  
It is used for database default connection. However you can keep it as null to take default database connection.

**drivers.database.table**  
It is used for storing update logs.

**drivers.database.archive_table**  
It is used for storing archived logs.


### Column setting
- This package gives you convenient way to change the column name of Models. [Doc](Adding-custom-column-name) 

You can also blacklist columns, which you don't like to watch changes of specific columns. [Doc](Adding-blacklist-column-name)   


## You can also add multiple authentication guards, for preserving logs  
`'auth' => [`  
   `'guards' => ['web', 'api']`   
`]`


## You can change your default model class  
`'model' => \App\AuditTrailLog::class]`