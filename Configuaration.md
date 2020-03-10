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
This package gives you convenient way to change the column name of Models.
For e.g: Your table has column name _reg_mobile_ instead you have to named column as _Registered Mobile No._
you can add as multiple column aliases in that, like this  
`'column' => [`  
   `'alias' => ['reg_mobile' => 'Registered Mobile No.', 'updated_at' => 'Last modified at']`   
`]`.

You can also blacklist columns, which you don't like to watch changes of specific columns.  
`'column' => [`  
   `'excepts' => ['created_at', 'updated_at', 'modified_at']`   
`]`.

You can add multiple authentication guards, for preserving logs  
`'auth' => [`  
   `'guards' => ['web', 'api']`   
`]`

You can change your default model class  
`'model' => \App\AuditTrailLog::class]`