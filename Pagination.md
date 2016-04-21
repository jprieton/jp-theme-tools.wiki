# Pagination

## Default use
```php
<?php jptt_pagination(); ?>
```

## Example of pagination filters
```php
<?php
// functions.php
/**
 * To filter class in nav element
 */
add_filter( 'jptt_pagination_nav_class', function ($class) {
	return $class . ' text-center';
} );
?>
```

```php
<?php
// functions.php
/**
 * To filter class in ul element
 * @see http://getbootstrap.com/components/#sizing
 */
add_filter( 'jptt_pagination_ul_class', function ($class) {
	return $class . ' pagination-lg';
} );
?>
```

## Overrides

`your-theme/jptt/global/pagination.php`

