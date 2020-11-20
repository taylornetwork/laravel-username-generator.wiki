# Change Log

**v2.5**

- Added ability for pre-filled usernames to go through generate process to allow for congruent username styles.
- Added checking for similar usernames using REGEXP or LIKE (LIKE is a fallback if REGEXP fails).
- Updated `composer.json` to support PHP 8.0 as well as 7.3
- Updated readme for better Laravel 8+ quickstart

**v2.4**

- This is a minor change but if you're using older versions of Laravel you may need to update your config file.
- Changed default User model from `App\User` to `App\Models\User` to mirror new Laravel versions (8.0+).
- Moved the adjective and noun word lists from the config file to a separate file, making the published config smaller and allowing you to create your own word lists if you wish.

**v2.3**

- Added support for random dictionary based usernames if a name is not provided. See the [generate](#generatename) method

**v2.2.2**

- Fixed bug where if a custom column name was used and set using `generatorConfig` it was not being passed through.
- Fixed support for overriding the `getName` method from `GeneratesUsernames`

**v2.2**

- Added support for minimum length

**v2.1**

- Switched to a driver based conversion
- Added email support

*Note: Nothing should break with this update but let me know if you have any issues.*

**v2.0**

- Removed support for deprecated `makeUsername` method
- `Generator` will now only accept an array of config as the optional constructing arguments
- Added `UsernameGenerator` facade