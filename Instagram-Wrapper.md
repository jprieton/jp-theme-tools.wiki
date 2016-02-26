
**Get latest Instagram post**
```
<?php

$endpoint = 'users/self/media/recent';
$args = array('count' => 1);

$instagram = new JPTT_Instagram();
$instagram->set_client_id( 'MY_CLIENT_ID' );
$instagram->set_access_token( 'MY_ACCESS_TOKEN' );
$response = $instagram->get_endpoint_transient( '$endpoint, $args );

```
[Instagram API Endponits](https://www.instagram.com/developer/endpoints/)