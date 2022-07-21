Render an `<input type="number" />` element.

## Settings

The available settings:

- `label` (string): The form element label.
- `description` (string): The form element description.
- `attributes` (array): Any HTML attribute in key/value format.
- `right-text` (string): A text to show at the right of the input.
- `spinner` (boolean): Whether to show a spinner. If you don't add this setting, it won't render the spinner.

## Usage

```php
<?php

use Roel\WP\Settings\Elements\Number;

$settings = array(
    'label'       => 'User Age',
    'description' => 'Insert the user\'s age.',
    'right-text'  => 'years old',
);

$number = new Number( 'user-age', $settings, 'rmr_settings' );

echo $number->render();
```

```php
<?php

use Roel\WP\Settings\Elements\Number;

$settings = array(
    'label'       => 'User Age',
    'description' => 'Insert the user\'s age.',
    'right-text'  => 'years old',
);

$number = new Number( 'user-age', $settings, 'rmr_settings' );

add_settings_field(
    $number->id(),
    $number->label(),
    array( $number, 'print' ),
    'your-page'
);
```

## Filters

Apply these filters to change the HTML output:

### `wp_number_element`

Change the HTML output for all registered number elements.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_number_element', 'prefix_change_number_output', 10, 2 );

function prefix_change_number_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```

### `wp_{$id}_number_element`

Change the HTML output for a specific number element.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_user-age_number_element', 'prefix_change_number_output', 10, 2 );

function prefix_change_number_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```