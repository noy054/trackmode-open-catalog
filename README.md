# TrackMode's Open Food Facts–derived catalog

Contains information from Open Food Facts and its contributors. TrackMode distributes this derivative database under the Open Database License 1.0. Individual database contents originating in Open Food Facts remain subject to the Database Contents License 1.0 as applicable. Where USDA FoodData Central data is included, its source-linked observations retain their CC0 status.

- [Open Food Facts](https://world.openfoodfacts.org/)
- [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/)
- [USDA FoodData Central reuse and attribution](https://fdc.nal.usda.gov/faq/)

המאגר כולל מידע מ־Open Food Facts ומקהילת התורמים שלו. מאגר הנתונים הנגזר של TrackMode מופץ ברישיון ODbL 1.0. נתוני USDA FoodData Central נשמרים עם ייחוס למקור ובכפוף ל־CC0.

## Download and data dictionary

The compressed download contains one UTF-8 JSON object per line. Use the market and GTIN together as the identifier. Keep GTINs as strings to retain leading zeros. The manifest gives the record count by market, byte length and SHA-256 hash.

Primary nutrition uses the record's stated measurement basis. A null value means unreported or unavailable. Zero is an explicit numeric value. The sodium legacy value uses the stored provider-dependent convention. For a unit-bearing sodium observation use a profile entry with its own unit and basis. The supplemental Open Food Facts and USDA profiles are independent observations. They may include different bases, units or preparation states.

The release includes the normalized product identity, taxonomy and nutrition derived for TrackMode. The database workbook, code, account and tracking data, image assets, private work notes, and unrelated collections are outside its scope. The separate unresolved-source cohort remains outside the export.

The public release must provide the archive and this notice without sign-in or a download charge. Show the versioned download on the public catalog-data page and link to that page alongside the existing in-app attribution. Retain prior versions and publish a matching update whenever the derived data changes.
