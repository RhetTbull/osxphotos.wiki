# Changes in Big Sur Photos from Catalina

- Non-jpeg files (`.heic`, `.png`, etc) that are edited are saved as `.heic`
  - `/Users/rhet/Pictures/Test-10.16.0.photoslibrary/resources/renders/7/7783E8E6-9CAC-40F3-BE22-81FB7051C266_1_201_a.heic`

- `ZGENERICASSET` table is now `ZASSET`

- Tables/columns for album join to find album details are now:
  - `"ALBUM_JOIN": "Z_26ASSETS.Z_3ASSETS"`
  - `"ALBUM_SORT_ORDER": "Z_26ASSETS.Z_FOK_3ASSETS"`