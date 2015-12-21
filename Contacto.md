El formulario de contacto se envían a usando ajax a `http://tusitio.com/wp-admin/admin-ajax.php`, el formulario de contacto será enviado al correo definido en las opciones del plugin

Los campos que se enviarán por correo se definen en el `functions.php` así
```php
<?php

// jQuery Forms
add_action('wp_enqueue_scripts', function() {
	wp_enqueue_script('jquery-form');
});

global $contact_fields;
$contact_fields = array(
	'contact-name' => 'Nombres',
	'contact-email' => 'Email',
	'contact-comments' => 'Comentarios'
);

?>
```

Formulario de contacto

```html
<form method="post" id="contact-form">
	
	<label for="contact-name">Nombres</label>
	<input type="text" name="contact-name" id="contact-name">
	
	<label for="contact-email">Email</label>
	<input type="email" name="contact-email" id="contact-email">
	
	<label for="contact-comments">Comentarios</label>
	<input type="text" name="contact-comments" id="contact-comments">
	
	<?php wp_nonce_field('send_contact_form') // requerido ?>
	
	<input type="hidden" name="action" value="send_contact_form">
	
	<button type="submit" id="send">Enviar</button>

</form>
```
Script para enviar el formulario usando `ajaxForm`

```html
<script>

  jQuery(function () {

      jQuery('#contact-form').ajaxForm({
          url: admin_url,
          data: {
          },
          dataType: 'json',
          beforeSubmit: function (formData, jqForm, options) {
              // optionally process data before submitting the form via AJAX
              jQuery('#send').attr('disabled', '').text('Enviando');
          },
          success: function (responseText, statusText, xhr, $form) {
              // code that's executed when the request is processed successfully
              jQuery('#send').removeAttr('disabled');
              if (responseText.success) {
                  jQuery('#send').text('Listo');
              } else {
                  jQuery('#send').text('Error');
              }
          }
      });
  });

</script>
```

Formulario con Bootstrap [bs-contact-form.php](https://github.com/jprieton/jp-basic/blob/master/templates/bs-contact-form.php)
