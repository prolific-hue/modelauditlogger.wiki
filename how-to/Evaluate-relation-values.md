## Evaluate relation values


Sometimes, you need to add others table data instead of current table, for e.g Every **Blog** has category_id, and category_id belongs to **Category**. So when user editted and change category, it evaluates category_id from catgeory [name]
  
```	
	public static function getEvalValues()
    {
    	return [
    		'category_id'=>['relation'=>'category', 'field'=>'name']
    	];
    }

	public function category()
	{
		return $this->hasOne(\App\Catgory::class);
	}
```