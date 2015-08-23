# Controls
All controls setting are required by default, set `'optional' => true` to allow a setting to be empty.

* text / email / url
* textarea / wp_editor (light)
* number
* toggle / switch / checkbox
* radio / radio image / buttonset
* multicheck
* slider
* color / alpha / palette / transparent
* font family / font weight
* select / dropdown / selectize / multiselect
* sortable (todo)
* tags / sortable tags
* dynamic color (**Premium**)
* dynamic size (**Premium**)

### WordPress native controls
You can use WordPress default controls as you can see in the demo, in this case you are in charge to handle the sanitization, defininig a 'sanitization_callback'

## Text
`pwpcp_text`

### Text args

| arg             | subargs       | type    | supported values            | default        | required |
| :-------------- | :------------ | :------ | :-------------------------- | :------------- | :------- |
| `'optional'`    |               | boolean |                             | `false`        | -        |
| `'label'`       |               | string  |                             | `''`           | ✔        |
| `'description'` |               | string  |                             | `''`           | -        |
| `'type'`        |               | string  |                             | `'pwpcp_text'` | ✔        |
| `'input_attrs'` |               | array   |                             | `array()`      | -        |
|                 | `'maxlength'` | number  | 1->...                      | `''`           | -        |
|                 | `'type'`      | string  | `'email'`,`'url'`, `'text'` | `'text'`       | -        |

### Text code sample
```php
'field-id' => array(
	'setting' => array(
		'default' => 'Some text',
		'transport' => 'postMessage',
	),
	'control' => array(
		'label' => __( 'Text', 'textdomain' ),
		'description' => __( 'A text field.', 'textdomain' ),
		'type' => 'pwpcp_text',
		'input_attrs' => array(
			'maxlength' => 15,
			'type' => 'email',
		),
	)
),
```

## Textarea
`pwpcp_textarea`

### Textarea args

| arg             | subargs       | type    | required | default            | supported values | 
| :-------------- | :------------ | :------ | :------- | :----------------- | :--------------- |
| `'optional'`    |               | boolean |          | `false`            |                  | 
| `'label'`       |               | string  | ✔        | `''`               |                  |
| `'description'` |               | string  |          | `''`               |                  |
| `'type'`        |               | string  |  ✔       | `'pwpcp_textarea'` |                  |
| `'allowHTML'`   |               | boolean |          | `false`            |                  |
| `'input_attrs'` |               | array   |          | `array()`          |                  |
|                 | `'maxlength'` | number  |          | `''`               | 1->...           |
|                 | `'rows'`      | number  |          | `4`                | 1->...           |
| `'wp_editor'`   |               | boolean/array |    | `false`            |                  |
|                 | `'toolbar1'`  | string  |          | `'styleselect,bold,italic,strikethrough,underline,blockquote,bullist,numlist,alignleft,aligncenter,alignright,undo,redo'` | | *a comma separated string* |
menubar: false,

### Textarea sample code
```php
'field-id' => array(
	'setting' => array(
		'default' => 'Lot of text',
		'transport' => 'postMessage',
	),
	'control' => array(
		'label' => __( 'Textarea', 'textdomain' ),
		'description' => __( 'A textarea field.', 'textdomain' ),
		'type' => 'pwpcp_textarea',
		'input_attrs' => array(
			'maxlength' => 130,
			'rows' => 5,
		),
		'wp_editor' => array(
			'toolbar1' => 'bold,italic,underline,undo,redo',
		),
	)
),
```

## Number
`pwpcp_number`

```php
'field-id' => array(
	'setting' => array(
		'default' => 14,
		'transport' => 'postMessage',
	),
	'control' => array(
		'label' => __( 'Number', 'textdomain' ),
		'description' => __( 'A number field.', 'textdomain' ),
		'type' => 'pwpcp_number', // required
		'input_attrs' => array( // optional
			'required' => true // default: false,
			'min' => 3 // default: null,
			'max' => 17 // default: null,
			'step' => 5 // default: null,
		),
	)
),
```

## Toggle
`pwpcp_toggle`

```php
'field-id' => array(
	'setting' => array(
		'default' => 1, // Either 1 or 0
		'transport' => 'postMessage',
	),
	'control' => array(
		'label' => __( 'Toggle', 'textdomain' ),
		'description' => __( 'Toggle on or off, 0 or 1', 'textdomain' ),
		'type' => 'pwpcp_toggle', // required
	)
),
```

## Multicheck
`pwpcp_multicheck`

```php
'field-id' => array(
	'setting' => array(
		'default' => json_encode( array( 'apple', 'orange', 'mango' ) ),
		'transport' => 'postMessage',
	),
	'control' => array(
		'label' => __( 'Social share', 'textdomain' ),
		'description' => __( 'Select some fruits', 'textdomain' ),
		'type' => 'pwpcp_multicheck',
		'choices' => array(
			'apple' => __( 'Apple', 'textdomain' ),
			'lemon' => __( 'Lemon', 'textdomain' ),
			'orange' => __( 'Orange', 'textdomain' ),
			'grape' => __( 'Grape', 'textdomain' ),
			'mango' => __( 'Mango', 'textdomain' ),
		),
	)
)