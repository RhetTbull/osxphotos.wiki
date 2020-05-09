Photos (and iPhotos as well as Aperture) stores data about the photos in the Photos library in a sqlite3 database file inside the `Photos Library.photoslibrary` folder.

osxphotos currently supports the following versions of the Photos database and associated MacOS version:
* Photos 2.0 (MacOS 10.12)
* Photos 3.0 (MacOS 10.13)
* Photos 4.0 (MacOS 10.14)
* Photos 5.0 (MacOS 10.15)

In Photos 2.0 - 4.0, the database format is very similar between versions.  Photos 5.0 appeared to be a complete rewrite with a completely different database structure.

In Photos 2.0 - 4.0, the sqlite3 database is located in:

    `~/Pictures/Photos Library.photoslibrary/database/photos.db`

In Photos 5.0, this file also exists but contains only metadata data about the library itself (e.g. which version of Photos created the library) and the actual photo metadata is located in:

    `~/Pictures/Photos Library.photoslibrary/database/Photos.sqlite`


