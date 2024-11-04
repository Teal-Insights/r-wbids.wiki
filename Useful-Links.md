## Key links

### Json file link
* https://datacatalogapi.worldbank.org/ddhxext/DatasetDownload?dataset_unique_id=0038015&version_id=

## Bulk download
There is a JSON file you may find useful in getting:

Resources - Individual links to each downloadable file (plus extension eg .xlsx).
Indicators - Information about series
Here is an R code to get resources and indicators:

ids_met <- jsonlite::fromJSON(txt = "https://datacatalogapi.worldbank.org/ddhxext/DatasetDownload?dataset_unique_id=0038015&version_id=")

resources <- ids_met[["resources"]]
indicators <- ids_met[["indicators"]]