### How-to

1) The model you need to watch changes. You just need to add trait `GenerateUpdateLogs`  

`<?php`  

`namespace App;`  
`use Illuminate\Database\Eloquent\Model;`  
`use GenerateUpdateLogs;`  
` `  
`class Blog extends Model`  
`{`  
    `use GenerateUpdateLogs;`  

2) Retrieving logs  
`<?php`    
`namespace App\Http\Controllers;`  
`use App\Blog;`  
` `  
`class BlogController {`  
` `  
`public function getLogs($id){`  
`$blog = Blog::findOrFail($id);`  
`return $blog->setAuditLogs()->latest()->get();`  
`}`
