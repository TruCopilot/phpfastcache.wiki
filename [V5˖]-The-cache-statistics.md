The V5 introduce a new **driverStatistic** object.
You can extend a specific driver like this:

```php
 $driverInstance = CacheManager::getInstance('driverName');
 $stats = $driverInstance->stats();// Returns a \Phpfastcache\Entities\DriverStatistic object
```


### `\Phpfastcache\Entities\DriverStatistic` API:
| Method                | Description                                                                                                             |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------|
| getInfo():_string_    | Return quick information about the driver instance                                                                      |
| getSize():_int\|null_ | Return the approximate size taken by the driver instance (in bytes) (null if unsupported by the driver)                 |
| getCount():_int_      | Return the approximate count of elements stored in a driver database (or collection if applicable). **Added in v9.2.3** |
| getData:_array_       | Return an array of item keys used by this driver instance **(deprecated as of v9.2.3, will be removed as of v10)**      |
| getRawData:_mixed_    | Return a bunch of random data provided by the driver himself. Any type can be provided, usually an array                |
