## Base :star: 

> :star: _Included only in Customize Plus Premium_

`pwpcp_panel`

### Features
- icons for panels, in the same fashion as WordPress native icons for panels.
- reset all section values to the factory state or to the initial session value, prompt for a confirmation.

### Example
```php
array(
	'subject' => 'panel',
	'id' => 'panel-id',
	'title' => __( 'Layout', 'textDomain' ),
	'type' => 'pwpcp_panel',
	'dashicon' => 157,
	'sections' => array(
		// here the sections arrays
	),
)
```