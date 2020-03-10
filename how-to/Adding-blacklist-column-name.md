## Adding blacklist column name  

You can add custom blacklist column name for all model which has trait `GenerateUpdateLogs`, by registering globally in `config/modelauditlogger.php`


```
'column' => [
   'excepts' => ['created_at', 'updated_at', 'modified_at']  
]
```


Or you can register locally in model  

```
public static function getIgnoredColumn()
{
	return ['updated_at'];
}
```