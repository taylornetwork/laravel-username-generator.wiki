# Basic Usage 

Once you have set up the package you can start using the Generator by either using the `UsernameGenerator` facade or by creating a new `Generator` instance. 

## Methods

### generate()

Accepts the name that will be converted to a username, or if empty will generate a random one.

```php
UsernameGenerator::generate('Test User');
```

Returns

```php
'testuser'
```

---

```php
UsernameGenerator::generate();
```

Returns a random adjective and noun using the word lists from [alenoir/username-generator](https://github.com/alenoir/username-generator). Similar to:

```php
'handsomesuit'
```

### generateFor()

Accepts a model as the only argument, it will look for a field that a registered driver handles and it will generate based on the first non-empty driver field.

#### Basic Examples

Given the model

```php
class User extends Model
{
	public $name = 'Test User';
}
```

You can pass the model to the `generateFor` method and the `$name` field will be converted. Where `$userModel` is an instance of the above model.

```php
UsernameGenerator::generateFor($userModel);
```

Returns

```php
'testuser'
```

---

Given the model

```php
class User extends Model
{
	public $email = 'test_user@example.com';
}
```

You can pass the model to the `generateFor` method and the `$email` field will be converted. Where `$userModel` is an instance of the above model.

```php
UsernameGenerator::generateFor($userModel);
```

Returns

```php
'testuser'
```

In the above case, the `$name` field did not exist on the model so the next driver was used, in this case, `$email` was converted using the email driver.

#### Additional Examples

Given the model

```php
class User extends Model
{
	public $fullName = 'Test User';
}
```

You can pass the model to the `generateFor` method, but since you want to use the name driver and the `$name` field does not exist, you can add a field map to the config. `$userModel` is an instance of the above model.

```php
$generator = new TaylorNetwork\UsernameGenerator\Generator();

$generator->setConfig([ 
	'field_map' => [ 
		'name' => 'fullName' 
	] 
]);

$generator->generateFor($userModel);
```

Returns

```php
'testuser'
```

In this case the `$name` field wasn't found but the `$fullName` was, so it was used with the name driver. The field map gets checked after the field for the driver is checked, so you can add a field map in the config and it will still look at all the fields.

### setDriver()

Accepts a string of either the key in the config of the registered driver, or the driver class. Returns an instance of `Generator`.

```php
UsernameGenerator::setDriver('email')->generate('testuser@example.com);
```

### setConfig()

Accepts an array of config to set on an instance.

```php
UsernameGenerator::setConfig([ 'separator' => '-', 'unique' => false ])->generate('Test User');
```
