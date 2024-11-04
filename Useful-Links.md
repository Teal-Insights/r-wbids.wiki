## Key links
### Home page link
* https://datacatalog.worldbank.org/search/dataset/0038015
### Json file link
* https://datacatalogapi.worldbank.org/ddhxext/DatasetDownload?dataset_unique_id=0038015&version_id=

## Bulk download
We can use the JSON file [link](https://datacatalogapi.worldbank.org/ddhxext/DatasetDownload?dataset_unique_id=0038015&version_id=) to download files in bulk. Once we read the JSON file into `R` we can therefore subset to get resources or indicators. Both resources or indicators are returned as data frames.Here is an R code to get resources and indicators:

### Resources - Individual links to each downloadable file (plus extension eg .xlsx).
```R
ids_met <- jsonlite::fromJSON(txt = "https://datacatalogapi.worldbank.org/ddhxext/DatasetDownload?dataset_unique_id=0038015&version_id=")

resources <- ids_met[["resources"]]
```
### Indicators - Information about series
```R
indicators <- ids_met[["indicators"]]
```
