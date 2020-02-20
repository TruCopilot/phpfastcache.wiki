## :warning: Please note that this feature has been removed as of the V8
:warning: It's been replaced by aggregated cluster support, [see migration guide](https://github.com/PHPSocialNetwork/phpfastcache/wiki/%5BV7%CB%96%5D-Migrating-your-code-to-the-V8#removal-of-fallback-feature)

------------------
In some case you want to be sure that a fallback cache is available if the main one fails for some reasons.
The code is pretty simple:

```php
$InstanceCache = CacheManager::getInstance('redis', [
  'fallback' => 'Files', 
  'path' => 'path/to/write/files/to'
]);
```

:exclamation: Until the V7 the fallback **does not** support the override of configuration.
Therefore you cannot put `Ssdb` as a fallback of `Redis` due to the conflict of the following options:
- port
- host
- password

As of the V7 this will ensure you a completely independant fallback configuration:
```php
$InstanceCache = CacheManager::getInstance('redis', new ConfigurationOption([
  'fallback' => 'Files', 
  'fallback_config' => new ConfigurationOption(/* ... */), 
  'path' => 'path/to/write/files/to'
]));
```

But `Files` will work (please note that as of the [V6.1](https://github.com/PHPSocialNetwork/phpfastcache/wiki/%5BV4%CB%96%5D-The-driver-options#hostauthenticating-options-) the `path` configuration can be conflicting).

:bangbang: When the fallback is configured and is triggered an *[E_USER_WARNING](http://php.net/manual/fr/errorfunc.constants.php#errorfunc.constants.errorlevels.e-user-warning)* error will be raised to alert you that your project is running in degraded mode.