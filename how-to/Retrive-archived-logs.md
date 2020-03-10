## Retrive archived logs


`<?php`    
`namespace App\Http\Controllers;`  
`use App\Blog;`  
` `  
`class BlogController {`  
` `  
`public function getLogs($id){`  
`$blog = Blog::findOrFail($id);`   
`$from = '2020-01-01';`  
`$to = '2020-03-01';`    
`return $blog->setArchiveAuditLogs($from, $to)->latest()->get();`  
`}`  

Not only that, but you also add condition like this  
`$blog->setAuditLogs()->where('user_id', \Auth::id())->orderBy('created_at', 'asc')->get()`  

### Please checkout below function for easy access  

All below function using same signature as laravel do.
`where, whereDate, whereBetween, whereNull, whereNotNull, whereIn, whereNotIn, orderBy, latest, skip, offset, limit, take, count, `

**whereDateBetween**
whereDateBetween method is used for filtering dates between (format Y-m-d)  
- `whereDateBetween(string $key, string $fromDate [, string $toDate = null]);`