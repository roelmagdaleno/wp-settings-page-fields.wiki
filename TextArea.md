Render an `<textarea />` element.

## Settings

The available settings:

- `label` (string): The form element label.
- `description` (string): The form element description.
- `attributes` (array): Any HTML attribute in key/value format.
- `placeholder` (string): The input placeholder.
- `rows` (int): Specifies the visible number of lines in a text area.
- `cols` (int): Specifies the visible width of a text area.

## Usage

```php
<?php

use Roel\WP\Settings\Elements\TextArea;

$settings = array(
    'label'       => 'Custom CSS',
    'description' => 'Insert your custom CSS here.',
);

$textarea = new TextArea( 'custom-css', $settings, 'rmr_settings' );

echo $textarea->render();
```

```php
<?php

use Roel\WP\Settings\Elements\TextArea;

$settings = array(
    'label'       => 'Custom CSS',
    'description' => 'Insert your custom CSS here.',
);

$textarea = new TextArea( 'custom-css', $settings, 'rmr_settings' );

add_settings_field(
    $textarea->id(),
    $textarea->label(),
    array( $textarea, 'print' ),
    'your-page'
);
```

## Filters

Apply these filters to change the HTML output:

### `wp_textarea_element`

Change the HTML output for all registered textarea elements.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_textarea_element', 'prefix_change_textarea_output', 10, 2 );

function prefix_change_textarea_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```

### `wp_{$id}_textarea_element`

Change the HTML output for a specific textarea element.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_custom-css_textarea_element', 'prefix_change_textarea_output', 10, 2 );

function prefix_change_textarea_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```