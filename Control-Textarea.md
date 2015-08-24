![Customize Plus Docs](https://lh6.googleusercontent.com/J78R8EYkTG769Wdp6jrRBHUQKyhtkyiDknC8dH4OioOat_t-VUEVsg6BxX_sUhJrg3uRGCdE31hRdGE=w1896-h848)

## Description
`pwpcp_textarea`

## Screenshots
![](https://lh6.googleusercontent.com/ylswnA2l3dMhJw2c7DuWitFTmY7m9nrQNA3Oygi6InP7Ms-ivZuqbdO6XXXLkCiqE5B7F5qh9PkMeJk=w1896-h848)  ![](https://lh4.googleusercontent.com/ozvpTMetuMPMFq7Xys0EWcqG7Po2hEE8duxcds6MvRVw_L61_3KRt7oQuyrVUoat3QT1OK9s2wS7ff0=w1896-h848)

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
