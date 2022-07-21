Render an `<select />` element.

## Settings

The available settings:

- `label` (string): The form element label.
- `description` (string): The form element description.
- `attributes` (array): Any HTML attribute in key/value format.
- `options` (array): The options to render with key/value format.

The `options` setting is an array with key/value. The value must be an array with these settings:

- `label` (string): The select element label.
- `attributes` (array): Any HTML attribute in key/value format.

## Usage

```php
<?php

use Roel\WP\Settings\Elements\Select;

$settings = array(
    'label'       => 'Animals',
    'description' => 'Select your favorite animal.',
    'options'     => array(
        'cat' => array( 'label' => 'Cat', 'attributes' => array( 'data-value' => 'another' ) ),
        'dog' => array( 'label' => 'Dog' ),
    ),
);

$select = new Select( 'animals', $settings, 'rmr_settings' );

echo $select->render();
```

```php
<?php

use Roel\WP\Settings\Elements\Select;

$settings = array(
    'label'       => 'Animals',
    'description' => 'Select your favorite animal.',
    'options'     => array(
        'cat' => array( 'label' => 'Cat', 'attributes' => array( 'data-value' => 'another' ) ),
        'dog' => array( 'label' => 'Dog' ),
    ),
);

$select = new Select( 'animals', $settings, 'rmr_settings' );

add_settings_field(
    $select->id(),
    $select->label(),
    array( $select, 'print' ),
    'your-page'
);
```

## Filters

Apply these filters to change the HTML output:

### `wp_select_element`

Change the HTML output for all registered select elements.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_select_element', 'prefix_change_select_output', 10, 2 );

function prefix_change_select_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```

### `wp_{$id}_select_element`

Change the HTML output for a specific select element.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_animals_select_element', 'prefix_change_select_output', 10, 2 );

function prefix_change_select_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```