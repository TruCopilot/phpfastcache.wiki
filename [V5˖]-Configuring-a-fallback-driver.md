In some case you want to be sure that a fallback cache is available if the main one fails for some reasons.
The code is pretty simple:

```php
$InstanceCache = CacheManager::getInstance('redis', [
  'fallback' => 'Files', 
  'path' => 'path/to/write/files/to'
]);
```

:exclamation: At the moment the fallback *does not* support the override of options.
Therefore you cannot put `Ssdb` as a fallback of `Redis` due to the conflict of the following options:
- port
- host
- password

But `Files` will work.

:bangbang: When the fallback is configured and is triggered an *[E_USER_WARNING](http://php.net/manual/fr/errorfunc.constants.php#errorfunc.constants.errorlevels.e-user-warning)* error will be raised to alert you that your project is running in degraded mode.