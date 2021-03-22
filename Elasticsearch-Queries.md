# ListingInfo

## GetByPrettyUrlName

Retrieve a single `ListingInfo ` with a pretty-url name exactly matching the name parameter.

```
POST /listpagev1/_search
Content-Type: application/x-ndjson

{
    "query": {
        "term": {"pretty_url_name": SEARCH_STRING}
    }
}
```


## GetByIds

Retrieve ListingInfo objects based on their c-codes. If a ListingInfo document is found with all of its c-codes matching all of the requested c-codes, it will be returned. If any ListingInfo objects are found such that the requested list of c-codes is a subset of the object's c-codes, then those objects will also be returned.

In practice, the only values returned should be the overridden version of the EVS record (if one exists), and the record which was overridden.

NOTE: The `UNIQUE_ID_STRING` value is a list of the requested c-code values, sorted into ascending order and concatenated with comma separators.
The `ID_LIST` value is an array of the same requested c-code values.

```
POST /listpagev1/_search
Content-Type: application/x-ndjson

{
    "query": {
        "terms": {"concept_id": [ID_LIST]}
    }
}
{
    "query": {
        "terms_set": {
            "concept_id": {
                "terms": [ID_LIST],
                "minimum_should_match_script": {
                    "source": "params.num_terms"
                }
            }
        }
        
    }
}
```


# LabelInformation


## Get

Look up a `LabelInformation` by matching the input name against either the pretty-url name or the identifier field.

**NOTE:** The same search value is specified twice, because it's a "_should_" (i.e. Logical OR).

```
POST /labelinformationv1/_search
Content-Type: application/x-ndjson

{
    "query": {
        "bool": {
            "should": [
                {"term": {"pretty_url_name": SEARCH_STRING}},
                {"term": {"id_string": SEARCH_STRING}}
            ]
        }
    }
}
```
