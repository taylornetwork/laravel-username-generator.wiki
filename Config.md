# Config

The config is stored in `config/username_generator.php`

You can override config on a new instance by `new Generator([ 'unique' => false ]);` etc.


| Key | Description | Default Value | Type |
|:---:|:------------|:-------------:|:----:|
| `unique` | Unique Username | `true` | boolean |
| `min_length` | Minimum username length | `0` | integer |
| `throw_exception_on_too_short` | Will throw an exception if the minimum length is not met, if false it will pad the username | `false` | boolean |
| `case` | Convert the username case; lower, upper, mixed | `'lower'` | string | 
| `separator` | Spaces will be converted to this separator | `''` | string |
| `model` | The model that the username's uniqueness will be verified against | `'App\Models\User'` | string |
| `column` | The column that the username is saved in on the model | `'username'` | string |
| `allowed_characters` | REGEX string of characters in a valid username, all others are removed before making it unique. | `'a-zA-Z '` | string |
| `generate_entered_username` | With GeneratesUsernames trait, if true will run a user's entered username through the generator to make unique and chane case, etc. | `true` | boolean |
| `prefer_regexp` | Prefer using the database REGEXP function to check uniqueness, as a fallback LIKE is used | `true` | boolean |
| `field_map` | When using the `generateFor` method if your model doesn't have the driver's field you can map it here | `[]` | array |
| `drivers` | Registered drivers, the first one will be the default but can use any in this array with the generator | (see config) | array |
| `dictionary` | Can add a custom noun and adjective wordlist rather than using the default one | (see config) | array |

