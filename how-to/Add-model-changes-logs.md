## Add model changes logs 

- You only need to add trait `GenerateUpdateLogs` . 

`<?php`  

`namespace App;`  
`use Illuminate\Database\Eloquent\Model;`  
`use GenerateUpdateLogs;`  
` `  
`class Blog extends Model`  
`{`  
    `use GenerateUpdateLogs;` 


_Tips: Sometimes you need to add some remarks with generated logs, you can achieve this by setting model log remark `ModelLogRemark::set('This remarks is used for debuging purpose.')` before model updating. By doing this, ModelAuditLogger save this remarks to `remarks` column when any changes detected._