On this page, we document some facts about data returned from the WB IDS API endpoint and from helper packages utilized by this package.

Guide: https://worldbank.github.io/debt-data/api-guide/ids-api-guide-r-1.html

# Geography data

```R
geographies_raw <- perform_request("country")
```

The data returned upon request for the `country` resource is a nested JSON array that looks like this:

```json
[
    {
        "id": "6",
        "name": "International Debt Statistics",
        "concept": [
            {
                "id": "country",
                "name": "country",
                "variable": [
                    {
                        "id": "AFG",
                        "value": "Afghanistan"
                    },
                    {
                        "id": "AGO",
                        "value": "Angola"
                    },
                    {
                        "...": "..."
                    },
                ]
            }
        ]
    }
]
```

R interprets the `[]` objects as lists and `{}` as named lists. We can convert a list of named lists stored in the "variable" key to a tibble with `purrr::map_dfr(geographies_raw[[1]]$concept[[1]]$variable, as_tibble)`.

Additionally, we can get a very nice table of tidy geography mappings from Christoph Scheuch's `wbwdi` package:

```R
colnames(geographies_wdi)
```

```
 [1] "geography_id"          "geography_iso2code"    "geography_name"
 [4] "geography_type"        "capital_city"          "region_id"
 [7] "region_iso2code"       "region_name"           "admin_region_id"
[10] "admin_region_iso2code" "admin_region_name"     "lending_type_id"
[13] "lending_type_iso2code" "lending_type_name"     "longitude"
[16] "latitude"
```

The `geography_type` column is either "Region" or "Country".

This can be supplemented with the `country_codes` table from the `stdgeography` package:

```R
colnames(country_codes)
```

```
 [1] "country"               "is_wb_country"         "wb_name"
 [4] "cldr_short_en"         "iso2c"                 "iso3c"
 [7] "iso3n"                 "imf"                   "continent"
[10] "country_name_en_regex"
```
# Counterpart data
```R
ids_pr_ca <- perform_request("counterpart-area")
```

The data returned upon request for the `Counterpart` resource is a nested JSON array that looks like this:
```json
[
  {
    "id": ["6"],
    "name": ["International Debt Statistics"],
    "concept": [
      {
        "id": ["counterpart-area"],
        "name": ["counterpart-area"],
        "variable": [
          {
            "id": ["001"],
            "value": ["Austria"]
          },
          {
            "id": ["002"],
            "value": ["Belgium"]
          },
          {
            "...": "..."
          },
        ]
      }
    ]
  }
]
```

# Series data
```R
ids_pr_series <- perform_request("series")
```

The data returned upon request for the `series` resource is a nested JSON array that looks like this:
```json
[
  {
    "id": ["6"],
    "name": ["International Debt Statistics"],
    "concept": [
      {
        "id": ["series"],
        "name": ["series"],
        "variable": [
          {
            "id": ["BM.GSR.TOTL.CD"],
            "value": ["Imports of goods, services and primary income (current US$)"]
          },
          {
            "id": ["BN.CAB.XOKA.CD"],
            "value": ["Current account balance (current US$)"]
          },
          {
            "...": "..."
          },
        ]
      }
    ]
  }
]
```

# Time data
```R
ids_years <- ids_get_unique_values("time")
```

The data returned upon request for the `time` resource is a nested JSON array that looks like this:
```json
[
  {
    "id": ["6"],
    "name": ["International Debt Statistics"],
    "concept": [
      {
        "id": ["time"],
        "name": ["time"],
        "variable": [
          {
            "id": ["YR1970"],
            "value": ["1970"]
          },
          {
            "id": ["YR1971"],
            "value": ["1971"]
          },
          {
            "...": "..."
          }
        ]
      }
    ]
  }
] 
```