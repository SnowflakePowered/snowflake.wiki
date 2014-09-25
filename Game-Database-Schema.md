|Column|Type|Description|Property Name|
|------|----|-----------|-------------|
|`platform_id`|TEXT|Platform ID associated with the game's platform|`PlatformId`|
|`uuid`|TEXT|Unique identifier for the game|`UUID`|
|`filename`|TEXT|The path to the game|`FileName`|
|`name`|TEXT|The human-readable name of the game|`Name`|
|`mediastorekey`|TEXT|The key of the `MediaStore` associated with the game|`MediaStore.MediaStoreKey` Used to create `MediaStore` object|
|`metadata`|TEXT|JSON-serialized representation of the game metadata|Deserialized to `Metadata`|
|*`settings`|TEXT|JSON-serialized representation of game settings|TBD|

*Settings format is TBD