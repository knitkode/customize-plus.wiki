![Customize Plus Docs](https://lh3.googleusercontent.com/a2UrrsCs3s-1omVINPLKDWphLX-h9rfI-Aa1yYJeSqoRhz1Ry8q54I2JuMuUE2HQWp1cWrY55KkbFhU=w1896-h848)

## Description
`pwpcp_text`

## Screenshots
![](https://lh6.googleusercontent.com/ylswnA2l3dMhJw2c7DuWitFTmY7m9nrQNA3Oygi6InP7Ms-ivZuqbdO6XXXLkCiqE5B7F5qh9PkMeJk=w1896-h848)  ![](https://lh4.googleusercontent.com/ozvpTMetuMPMFq7Xys0EWcqG7Po2hEE8duxcds6MvRVw_L61_3KRt7oQuyrVUoat3QT1OK9s2wS7ff0=w1896-h848)

## Videos
coming


## Code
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

## Args

| arg             | subargs       | type    | supported values            | default        | required |
| :-------------- | :------------ | :------ | :-------------------------- | :------------- | :------- |
| `'optional'`    |               | boolean |                             | `false`        | -        |
| `'label'`       |               | string  |                             | `''`           | ✔        |
| `'description'` |               | string  |                             | `''`           | -        |
| `'type'`        |               | string  |                             | `'pwpcp_text'` | ✔        |
| `'input_attrs'` |               | array   |                             | `array()`      | -        |
|                 | `'maxlength'` | number  | 1->...                      | `''`           | -        |
|                 | `'type'`      | string  | `'email'`,`'url'`, `'text'` | `'text'`       | -        |