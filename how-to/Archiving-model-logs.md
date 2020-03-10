## Archiving model logs


- It is good practice to move/archive your old logs for better performance
- You can achieve this by running following commands `php artisan audit_logger:archive`
- You can also archive only columns `php artisan audit_logger:archive --table=blogs,categories`


_Tips: You can add above commands in your task scheduler, to automate archiving of log datas.  
`$schedule->command('audit_logger:archive')->monthlyOn(10, '03:00');`_ 