## Retrieving Model logs 

```
<?php    
namespace App\Http\Controllers;  
use App\Blog;  
   
class BlogController extend Controllers{  
   
	public function getLogs($id){  
		$blog = Blog::findOrFail($id);  
		return $blog->setAuditLogs()->latest()->get();  
	}
} 
```  


Not only that, but you also add condition like this  
`$blog->setAuditLogs()->where('user_id', \Auth::id())->orderBy('created_at', 'asc')->get()`  

### Please checkout below function for easy access  

All below function using same signature as laravel do.
`where, whereDate, whereBetween, whereNull, whereNotNull, whereIn, whereNotIn, orderBy, latest, skip, offset, limit, take, count, `

**whereDateBetween**
whereDateBetween method is used for filtering dates between (format Y-m-d)  
- `whereDateBetween(string $key, string $fromDate [, string $toDate = null]);`