Render an `<input type="hidden" />` element.

## Settings

The available settings:

- `label` (string): The form element label.
- `description` (string): The form element description.
- `attributes` (array): Any HTML attribute in key/value format.

## Usage

```php
<?php

use Roel\WP\Settings\Elements\Hidden;

$hidden = new Hidden( 'api-key', array(), 'rmr_settings' );

echo $hidden->render();
```

```php
<?php

use Roel\WP\Settings\Elements\Hidden;

$hidden = new Hidden( 'api-key', array(), 'rmr_settings' );

add_settings_field(
    $hidden->id(),
    $hidden->label(),
    array( $hidden, 'print' ),
    'your-page'
);
```

## Filters

Apply these filters to change the HTML output:

### `wp_hidden_element`

Change the HTML output for all registered hidden elements.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_hidden_element', 'prefix_change_hidden_output', 10, 2 );

function prefix_change_hidden_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```

### `wp_{$id}_hidden_element`

Change the HTML output for a specific hidden element.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_api-key_hidden_element', 'prefix_change_hidden_output', 10, 2 );

function prefix_change_hidden_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```