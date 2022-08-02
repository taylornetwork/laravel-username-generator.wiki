To generate a username, you'll need to pass some text to the `generate` method of a `Generator` instance.

# Generator Instance

## Simple Example

```php
$generator = new TaylorNetwork\UsernameGenerator\Generator();

$generator->generate('test user');
```

Returns

```php
'testuser'
```

## Per-instance Config

You can specify any config on the instance itself to override defaults.

See [Config](https://github.com/taylornetwork/laravel-username-generator/wiki/Config) docs.

```php
$generator = new TaylorNetwork\UsernameGenerator\Generator([
	'separator' => '_',
	'case'      => 'upper',
]);

$generator->generate('test user');
```

Returns

```php
'TEST_USER'
```

# UsernameGenerator Facade

## Simple Example

```php
UsernameGenerator::generate('test user');
```

Returns

```php
'testuser'
```

## Per-instance Config

You can specify any config on the instance itself to override defaults.

See [Config](https://github.com/taylornetwork/laravel-username-generator/wiki/Config) docs.

```php
UsernameGenerator::setConfig([
	'separator' => '_',
	'case'      => 'upper',
])->generate('test user');
```

Returns

```php
'TEST_USER'
```

---

[Next (More Examples)](https://github.com/taylornetwork/laravel-username-generator/wiki/More-Examples)