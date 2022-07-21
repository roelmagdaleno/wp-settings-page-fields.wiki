Render an `<input type="checkbox" />` element.

## Settings

The available settings:

- `label` (string): The form element label.
- `description` (string): The form element description.
- `attributes` (array): Any HTML attribute in key/value format.

## Usage

```php
<?php

use Roel\WP\Settings\Elements\Checkbox;

$settings = array(
    'label'       => 'Allow user?',
    'description' => 'Allow user to do current action.',
);

$checkbox = new Checkbox( 'allow-user', $settings, 'rmr_settings' );

echo $checkbox->render();
```

```php
<?php

use Roel\WP\Settings\Elements\Checkbox;

$settings = array(
    'label'       => 'Allow user?',
    'description' => 'Allow user to do current action.',
);

$checkbox = new Checkbox( 'allow-user', $settings, 'rmr_settings' );

add_settings_field(
    $checkbox->id(),
    $checkbox->label(),
    array( $checkbox, 'print' ),
    'your-page'
);
```

## Filters

Apply these filters to change the HTML output:

### `wp_checkbox_element`

Change the HTML output for all registered checkbox elements.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_checkbox_element', 'prefix_change_checkbox_output', 10, 2 );

function prefix_change_checkbox_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```

### `wp_{$id}_checkbox_element`

Change the HTML output for a specific checkbox element.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_allow-user_checkbox_element', 'prefix_change_checkbox_output', 10, 2 );

function prefix_change_checkbox_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```