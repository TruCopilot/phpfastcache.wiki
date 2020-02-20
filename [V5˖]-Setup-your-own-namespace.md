> :warning: Please note that this feature is deprecated as of **V7**. [See here](https://github.com/PHPSocialNetwork/phpfastcache/wiki/%5BV7%CB%96%5D-Override-a-core-driver-%7C-Setup-a-custom-driver) how to override a core driver or setup a custom one.

As of the V5 you can set your own namespace, allowing you by this way to fully override existing drivers:

```php
use phpFastCache\CacheManager;

$yourNamespacePath = 'Somewhere\In\Your\Project';

CacheManager::setNamespacePath($yourNamespacePath);
$itemPool = CacheManager::Files([]);// Will return the following object:

if($itemPool instanceof \Somewhere\In\Your\Project\Files\Driver){
   // This code will return true
}

```

Please note `CacheManager::setNamespacePath()` requires to be a fully qualified name to avoid any bug.


