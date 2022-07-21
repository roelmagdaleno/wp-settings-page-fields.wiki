Render an `<input type="text" />` element.

## Settings

The available settings:

- `label` (string): The form element label.
- `description` (string): The form element description.
- `attributes` (array): Any HTML attribute in key/value format.
- `placeholder` (string): The input placeholder.
- `spinner` (boolean): Whether to show a spinner. If you don't add this setting, it won't render the spinner.

## Usage

```php
<?php

use Roel\WP\Settings\Elements\Text;

$settings = array(
    'label'       => 'API Key',
    'description' => 'Insert the API Key.',
);

$text = new Text( 'api-key', $settings, 'rmr_settings' );

echo $text->render();
```

```php
<?php

use Roel\WP\Settings\Elements\Text;

$settings = array(
    'label'       => 'API Key',
    'description' => 'Insert the API Key.',
);

$text = new Text( 'api-key', $settings, 'rmr_settings' );

add_settings_field(
    $text->id(),
    $text->label(),
    array( $text, 'print' ),
    'your-page'
);
```

## Filters

Apply these filters to change the HTML output:

### `wp_text_element`

Change the HTML output for all registered text elements.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_text_element', 'prefix_change_text_output', 10, 2 );

function prefix_change_text_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```

### `wp_{$id}_text_element`

Change the HTML output for a specific text element.

**Parameters**

- `$html` (string): The HTML output.
- `$settings` (array): The form element settings.

**Usage**

```php
<?php

add_filter( 'wp_api-key_text_element', 'prefix_change_text_output', 10, 2 );

function prefix_change_text_output( string $html, array $settings ) {
   // Manipulate $html variable here...
   return $html;
}
```