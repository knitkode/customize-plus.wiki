![Customize Plus Docs](https://lh3.googleusercontent.com/a2UrrsCs3s-1omVINPLKDWphLX-h9rfI-Aa1yYJeSqoRhz1Ry8q54I2JuMuUE2HQWp1cWrY55KkbFhU=w1896-h848)

## Description
`pwpcp_textarea`

## Screenshots
![](https://lh4.googleusercontent.com/wx7wG5jJHIsJSUh9LKUkg6x1SbeNICRd0MekJTOF0I_JP4qGXVKQ0nfmNky9jV_iFpQ6akyzgAJGIWE=w1896-h848)

## Videos
coming


## Code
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

## Args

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