Details of all the config options, select one from the list to view more details.

- [Unique (`'unique'`)](#unique)
- [Minimum Length (`'min_length'`)](#minimum-length)
- [Throw an Exception on Too Short (`'throw_exception_on_too_short'`)](#throw-exception-on-too-short)
- [Maximum Length (`'max_length'`)](#maximum-length)
- [Throw an Exception on Too Long (`'throw_exception_on_too_long'`)](#throw-exception-on-too-long)
- [Character Case (`'case'`)](#character-case)
- [Separator (`'separator'`)](#separator)
- [Model (`'model'`)](#model)
- [Username Column (`'column'`)](#username-column)
- [Validate Characters (`'validate_characters'`)](#validate-characters)
- [Allowed Characters (`'allowed_characters'`)](#allowed_characters)
- [Character Encoding (`'encoding'`)](#character-encoding)
- [Convert to ASCII (`'convert_to_ascii'`)](#convert-to-ascii)
- [Language (`'language'`)](#language)
- [Generate on Entered Usernames (`'generate_entered_username'`)](#generate-on-entered-usernames)
- [Prefer SQL REGEXP Function (`'prefer_regexp'`)](#prefer-sql-regexp-function)
- [Field Map (`'field_map'`)](#field-map)
- [Increment Max Attempts (`'increment_max_attempts'`)](#increment-to-make-unique-max-attempts)
- [Registered Drivers (`'drivers'`)](#registered-drivers)
- [Alternate Dictionary (`'dictionary'`)](#alternate-dictionary)


## Unique

**Key:** `'unique'`

**Type:** `Boolean`

**Default Value:**

```php
false
```

**Description:**

Should the username be unique to the [Model](#model) class?


## Minimum Length

**Key:** `'min_length'`

**Type:** `Integer`

**Default Value:**

```php
0
```

**Description:**

What is the minimum length a username needs to be?

**Notes:**

Set to `0` to not enforce.


## Throw Exception on Too Short

**Key:** `'throw_exception_on_too_short'`

**Type:** `Boolean`

**Default Value:**

```php
false
```

**Description:**

Throw a `UsernameTooShortException` if username is shorter than the [`'min_length'`](#minimum-length)?

**Notes:**

Set to `false` to automatically pad the username to make it longer.


## Maximum Length

**Key:** `'max_length'`

**Type:** `Integer`

**Default Value:**

```php
0
```

**Description:**

What is the maximum length a username can be?

**Notes:**

Set to `0` to not enforce.


## Throw Exception on Too Long

**Key:** `'throw_exception_on_too_long'`

**Type:** `Boolean`

**Default Value:**

```php
false
```

**Description:**

Throw a `UsernameTooLongException` if username is longer than the [`'max_length'`](#maximum-length)?

**Notes:**

Set to `false` to automatically reduce the length of the username.


## Character Case

**Key:** `'case'`

**Type:** `String`

**Default Value:**

```php
'lower'
```

**Description:**

Function to transform the string's casing. 

Suggested:

- `'lower'`
- `'upper'`
- `'title'`

**Notes:**

- Uses the [Illuminate\Support\Str](https://github.com/illuminate/support/blob/master/Str.php) class behind the scenes. You can use any [string function](https://laravel.com/docs/master/helpers#strings-method-list) that accepts 1 parameter and returns the transformed text.
- Ignore using `'mixed'` (or any other value).


## Separator

**Key:** `'separator'`

**Type:** `String`<sup>\*</sup>

**Default Value:**

```php
''
```

**Description:**

Character to replace all spaces between words with.

Suggested:

- `''`
- `'_'`
- `'-'`

**Notes:**

<sup>\*</sup> Should probably be a single character, but can be multiple.


## Model

**Key:** `'model'`

**Type:** `String`

**Default Value:**

```php
\App\Models\User::class
```

**Description:**

Model to check username's uniqueness against.

**Notes:**

- Model **must** use the [`FindSimilarUsernames`](#) trait.


## Username Column

**Key:** `'column'`

**Type:** `String`

**Default Value:**

```php
'username'
```

**Description:**

Username column to use for unique check on model.


## Validate Characters

**Key:** `'validate_characters'`

**Type:** `Boolean`

**Default Value:**

```php
true
```

**Description:**

Should we validate characters with RegEx? Will use the `'allowed_characters'` as the expression.


## Allowed Characters

**Key:** `'allowed_characters'`

**Type:** `String`<sup>\*</sup>

**Default Value:**

```php
'a-zA-Z\s '
```

**Description:**

Characters (or character sets) that are allowed in the final username. All characters not in this expression are automatically replaced by `''`. If you are using different character sets (`'\p{Greek}'` for example) that you want in the final username, be sure to change [`'convert_to_ascii'`](#convert-to-ascii) to `false`.

Suggested:

- `'a-zA-Z\s '`
- `'\p{Latin}\s '`

**Notes:**

<sup>\*</sup> A regular expression, without the exterior quotes. 


## Character Encoding

**Key:** `'encoiding'`

**Type:** `String`

**Default Value:**

```php
'UTF-8'
```

**Description:**

Encoding to use with the `mb_*` PHP string helpers. `'UTF-8'` is likely fine for most cases.


## Convert to ASCII

**Key:** `'convert_to_ascii'`

**Type:** `Boolean`

**Default Value:**

```php
true
```

**Description:**

Instead of working with other character sets, convert input to ASCII immediately.


**Notes:**

Set to `false` if you use any other character sets set out in [`'allowed_characters'`](#allowed-characters).


## Language

**Key:** `'language'`

**Type:** `String`

**Default Value:**

```php
'en'
```

**Description:**

Used when converting the input to ASCII.


## Generate on Entered Usernames

**Key:** `'generate_entered_username'`

**Type:** `Boolean`

**Default Value:**

```php
true
```

**Description:**

If a user supplies their own username, should it be passed through the generator to make sure all usernames are the same?

**Notes:**

This only applies if your [`'model'`](#model) is also using the [`GeneratesUsernames`](#) trait.


## Prefer SQL REGEXP Function

**Key:** `'prefer_regexp'`

**Type:** `Boolean`

**Default Value:**

```php
false
```

**Description:**

Prefer using the SQL `REGEXP` function for finding similar usernames? 

If set to `false` the SQL `LIKE` function will be used to find similar usernames.

If set to `true` the SQL `REGEXP` function will attempt to find similar usernames, if that fails, `LIKE` will be used.


## Field Map

**Key:** `'field_map'`

**Type:** `Array`

**Default Value:**

```php
[]
```

**Description:**

In some cases, your [`'model'`](#model) field structure won't match that of the driver you're using. In that case you may need to use a field map. Here you can define the driver's field key to what it is on your model.

For example if your model has a `fullName` field, since the `NameDriver` looks for a `name` field:

```php
[
    'name' => 'fullName',
]
```


## Increment to Make Unique (Max Attempts)

**Key:** `'increment_max_attempts'`

**Type:** `Integer`

**Default Value:**

```php
100
```

**Description:**

If the username fails to become unique after using other methods, the last number will be incremented until a unique value is given, this option limits the amount of attempts it can make. 

This is used in a loop so if you put the value too high the execution time may suffer, but this is a last resort attempt to make the username unique.


## Registered Drivers

**Key:** `'drivers'`

**Type:** `Array`

**Default Value:**

```php
[
    'name'  => \TaylorNetwork\UsernameGenerator\Drivers\NameDriver::class,
    'email' => \TaylorNetwork\UsernameGenerator\Drivers\EmailDriver::class,
]
```

**Description:**

All the regiestered drivers and their keys. 

The first item in this array is the default driver used.

Anything in this array can be used by the `setDriver('driverKey')` method or the `::usingDriverKey()` static method. 


## Alternate Dictionary

**Key:** `'dictionary'`

**Type:** `Array`

**Default Value:**

```php
[
    'adjectives' => [],
    'nouns'      => [],
]
```

**Description:**

If you don't want to use the default word lists, add your own `'nouns'` and `'adjectives'` word lists here.

Default word lists from [alenoir/username-generator](https://github.com/alenoir/username-generator)