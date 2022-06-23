### ⚠️ This Wiki Page needs to be updated as it is currently outdated


PhpFastCache offers you some custom Exception to help you to manage there error more easily.

* _\phpFastCache\Exceptions\phpFastCacheCoreException_
  * **Description**: Generally trowed when a core-related error appears, or when an unclassified kind of error appears.
  * **Version**: `V5, V6`
* _\phpFastCache\Exceptions\phpFastCacheDriverCheckException_
  * **Description**: Only trowed when a driver cannot get initialized.
  * **Version**: `V5, V6`
* _\phpFastCache\Exceptions\phpFastCacheDriverException_
  * **Description**: Only trowed when a driver encountered an issue which is not related to initialization.
  * **Version**: `V5, V6`
* _\phpFastCache\Exceptions\phpFastCacheIOException_
  * **Description**: Only trowed when an I/O operation has failed. Few drivers can trigger this kind of exception: Files, Leveldb, Sqlite
  * **Version**: `V6`
* _\phpFastCache\Exceptions\phpFastCacheRootException_
  * **Description**: The root Exception of all Exception above. This allow you to catch any PhpFastCache-related exception.
  * **Version**: `V6`





⚠️ Please note that as of the V6, **all** Exceptions make extends of **\phpFastCache\Exceptions\phpFastCacheRootException**