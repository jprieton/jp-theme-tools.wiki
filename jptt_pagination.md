####Description
Shows the Bootstrap pagination component

####Usage
```php
jptt_pagination( string $type = 'default'); 
// or Bootstrap alias
bootstrap_pagination( string $type = 'default');
```

####Parameters

**`$type`**<br/>
&nbsp; &nbsp; &nbsp; &nbsp; _(string) (Optional)_ Pagination type. <br/>
&nbsp; &nbsp; &nbsp; &nbsp; _Default value: default_ 

#### Possible values for $type
* `'default'` Bootstrap default pagination component
* `'pager'` Bootstrap pager component

####Filters
```php
(string) jptt_pagination_default_nav_class
(string) jptt_pagination_default_ul_class
(string) jptt_pagination_pager_nav_class
(string) jptt_pagination_pager_ul_class
```

#### Override template
```
/your-theme/jptt/global/pagination-default.php
/your-theme/jptt/global/pagination-pager.php
```

#### Resources
* http://getbootstrap.com/components/#pagination
