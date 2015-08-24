## Base :star: 

> :star: _Included only in Customize Plus Premium_

`pwpcp_section`

### Features
- icons for sections, in the same fashion as WordPress native icons for panels.
- reset all section values to the factory state or to the initial session value, prompt for a confirmation.

### Example
```php
array(
	'subject' => 'section',
	'id' => 'section',
	'title' => __( 'Color controls', 'textDomain' ),
	'type' => 'pwpcp_section',
	'dashicon' => 309,
	'fields' => array(
		// here the controls arrays
	),
)
```