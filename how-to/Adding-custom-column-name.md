## Adding custom column name for log saving  

You can add custom column name for all model which has trait `GenerateUpdateLogs`, by registering globally in `config/modelauditlogger.php`

```
'column' => [  
   'alias' => ['reg_mobile' => 'Registered Mobile No.', 'updated_at' => 'Last modified at']   
]
```

Or you can register locally in model  
```
public static function getColumnAlias()
{
	return [
		'category_id'=>'category',
		'body' => 'description'
	];
}
```