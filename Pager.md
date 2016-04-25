# Pager

### Usage
```php
<?php jptt_pager(); ?>
```

### Aliases
```php
<?php bootstrap_pager(); ?>
```

### Filters
```php
<?php
// functions.php

/**
 * To filter class in nav element
 */
add_filter( 'jptt_pager_nav_class', function ($class) {
	return $class . ' your-nav-css';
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
	return $class . ' your-ul-css';
} );
?>
```

### Override

`your-theme/jptt/global/pager.php`
