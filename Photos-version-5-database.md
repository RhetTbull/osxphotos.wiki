The full schema of the Photos 5 database is available [here](https://github.com/RhetTbull/osxphotos/wiki/Photos-5-database-schema).

`PhotosDB._process_database5()` reads the `Photos.sqlite` file to extract all known metadata. 

The primary tables of concern are:

|Table Name|Description|
|---|---|
|ZGENERICASSET|The primary table with information on photo assets containing filename, directory, favorite, created date, etc.|
|ZADDITIONALASSETATTRIBUTES|Additional info on photos including original name, title, etc.|
|ZPERSON|Names of persons detected in photos|
|ZDETECTEDFACE|Faces detected in photos|
|ZGENERICALBUM|Information about albums|
|Z_26ASSETS|Needed to join albums to photos <sup>[1](#assets-join-table)</sup>|
|ZKEYWORD|Information about keywords|
|ZASSETDESCRIPTION|The photo description (e.g. text typed into Photos by the user)|
|ZUNMANAGEDADJUSTMENT|Information about edited photos|
|ZINTERNALRESOURCE|Appears to be information on every internal resource used by Photos; used by osxphotos to find which photos are available locally or in iCloud|
|ZCLOUDMASTER|Information about photos in iCloud; used to determine which photos have been synched to the cloud|
|ZUNIFORMTYPEIDENTIFIER|Used to determine the UTI (file type) for photos in the library|
|Z_PRIMARYKEY|Defines the Core Data entity types in use by the Photos libary|

## Core Data

Under the hood, Photos.app uses [Core Data](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreData/index.html) to mediate access to the Photos library which is the source of the `Z` prefix on table and column names. Of particular note is the `Z_PRIMARYKEY` table which defines all the entities of the data model. Every record has an entity id `Z_ENT`, name `Z_NAME`, parent entity `Z_SUPER`, and its max record ID `Z_MAX`. Each root entity (`Z_SUPER = 0`) has a corresponding sqlite table named `Z${Z_NAME}` which contains all the records for itself and any child entities. For example, the `ZGENERICALBUM` table contains all the 'Album', 'Folder', 'ImportSession', etc records.

![photos-z_primarykey](https://user-images.githubusercontent.com/42419/86415227-36866c80-bc7b-11ea-8cff-46830ced9bae.png)

## Albums

**TODO** Document the following

* [ ] Joining assets
* [ ] Smart albums (e.g. 'FetchingAlbum')
  - [`ZUSERQUERYDATA` looks like an `NSPredicate`](https://nshipster.com/nspredicate/#using-nspredicate-with-core-data)
* [ ] Import sessions
* [ ] Folder hierarchy
* [ ] Sorting

---
<a name="assets-join-table">1</a>: This is actually a dynamically named table of the form `Z_##ASSETS`. The ## is the `Z_ENT` value for the record with `Z_NAME = 'Album'` from the `Z_PRIMARYKEY` table. It always appears to be 26 for the macOS Photos library but in [this post](https://www.forensicmike1.com/2019/05/02/ios-photos-sqlite-forensics/) it is `Z_23ASSETS` for an iOS Photos library.