```
<?php

/** Get latest Instagram post */

$params = array(
    'access_token' => 'MY_ACCESS_TOKEN'
);

$endpoint = 'users/self/media/recent';
$args = array( 'count' => 1 );

$instagram = new JPTT_Instagram( $params );
$response = $instagram->get_endpoint_transient(  '$endpoint, $args );

```

```
<?php

/** Get latest Instagram post (alternative) */

$instagram = new JPTT_Instagram();
$instagram->set_access_token( 'MY_ACCESS_TOKEN' );
$response = $instagram->get_endpoint_transient(  'users/self/media/recent', 'count=1' );

```
[Instagram API Endponits](https://www.instagram.com/developer/endpoints/)