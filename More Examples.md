# With a Separator

**Instance:**

```php
$generator = new Generator([ 'separator' => '_' ]);
$generator->generate('Some User');
```

**Facade:**

```php
UsernameGenerator::setConfig([ 'separator' => '_' ])->generate('Some User');
```

**Returns:**

```php
'some_user'
```


# Upper Case

See [Character Case](https://github.com/taylornetwork/laravel-username-generator/wiki/Config#character-case) config options for more details on what can be used here.

**Instance:**

```php
$generator = new Generator([ 'case' => 'upper' ]);
$generator->generate('Some User');
```

**Facade:**

```php
UsernameGenerator::setConfig([ 'case' => 'upper' ])->generate('Some User');
```

**Returns:**

```php
'SOMEUSER'
```


# Minimum Length

By default, if the username is too short, a random digit will be appended.

**Instance:**

```php
$generator = new Generator([ 'min_length' => '6' ]);
$generator->generate('Test');
```

**Facade:**

```php
UsernameGenerator::setConfig([ 'min_length' => '6' ])->generate('Test');
```

**Returns:**

Where `0` is a random digit:

```php
'test00' 
```

**Note:**

Updating the `'throw_exception_on_too_short'` config to `true` would throw a `UsernameTooShortException` instead.

```php
UsernameGenerator::setConfig([ 
	'min_length'                   => '6',
	'throw_exception_on_too_short' => true,
])->generate('Test');
```


# Maximum Length

By default the length will be trimmed and made unique. In the case the generator is unable to make the username the right length and have it be unique, a `GeneratorException` will be thrown.

**Instance:**

```php
$generator = new Generator([ 'max_length' => '6' ]);
$generator->generate('Test User');
```

**Facade:**

```php
UsernameGenerator::setConfig([ 'max_length' => '6' ])->generate('Test User');
```

**Returns:**

```php
'testus' 
```

**Note:**

Updating the `'throw_exception_on_too_long` config to `true` would throw a `UsernameTooLongException` instead.

```php
UsernameGenerator::setConfig([ 
	'max_length'                  => '6',
	'throw_exception_on_too_long' => true,
])->generate('Test User');
```


# Other Character Sets

By default, the generator converts all text to ASCII, and then only allows the Latin character sets. In the case of using other sets, you must set `'convert_to_ascii'` to `false` and include the additional sets in the `'allowed_characters'` config option.

**Instance:**

```php
$generator = new Generator([ 
	'allowed_characters' => '\p{Greek}\p{Latin}\s ',
    'convert_to_ascii'   => false,
]);
$generator->generate('Αυτό είναι ένα τεστ');
```

**Facade:**

```php
UsernameGenerator::setConfig([
	'allowed_characters' => '\p{Greek}\p{Latin}\s ',
    'convert_to_ascii'   => false,
])->generate('Αυτό είναι ένα τεστ');
```

**Returns:**

```php
'αυτόείναιένατεστ' 
```


# Using a Different Driver

By default, the generator uses the `NameDriver`. 

To use the included `EmailDriver`:

**Instance:**

```php
$generator = new Generator();
$generator->setDriver('email');
$generator->generate('test@example.com');
```

**Facade:**

```php
UsernameGenerator::setDriver('email')->generate('test.user@example.com');

// Or you can use the static method 'usingDriverKey()'...

UsernameGenerator::usingEmail()->generate('test.user@example.com');
```

**Returns:**

```php
'testuser' 
```

**Note:**

You can extend the driver to create your own. See [Custom Drivers](https://github.com/taylornetwork/laravel-username-generator/wiki/Custom-Drivers)

---

[Next (GeneratesUsernames Trait)](https://github.com/taylornetwork/laravel-username-generator/wiki/GeneratesUsernames-Trait)

