# EvsRecord


## GetAll

Access to all `EvsRecord` objects in the system.

```
POST /listinginfov1/ListingInfo/_search
Content-Type: application/x-ndjson

{
    "query": {
        "bool": {
            "must": {"term": {"type": "EvsRecord"}},
            "must_not": {"term": {"type": "OverrideRecord"}}
        }
    }
    ,"sort": [ {"name.label": {}}]
    ,"from": 0
    ,"size": 50
}
```

## GetByPrettyUrlName

Retrieve a single `EvsRecord` with a pretty-url name exactly matching the name parameter.

```
POST /listinginfov1/ListingInfo/_search
Content-Type: application/x-ndjson

{
    "query": {
        "bool": {
            "must": [
                {"term": {"pretty_url_name": SEARCH_STRING} },
                {"term": {"type": "EvsRecord"} }
            ]
        }
    }
}
```


## GetByIds

Retrieve a single `EvsRecord` object with a list of c-codes which is includes the list from the ccode parameter.

**NOTE** The `ID_LIST` parameter is an _array_ of c-codes. The EvsRecord version of the method only requires a subset of the record’s codes.

```
POST //listinginfov1/ListingInfo/_search
Content-Type: application/x-ndjson

{
    "query": {
        "bool": {
            "must": [
                {"terms": {"concept_id": [ID_LIST]}},
                {"term": {"type": "EvsRecord"}}
            ]
        }
    }
}
```

# OverrideRecord



## GetAll

Access to all `OverrideRecord` objects in the system.

```
POST /listinginfov1/ListingInfo/_search
Content-Type: application/x-ndjson

{
    "query": {
        "bool": {
            "must": {"term": {"type": "OverrideRecord"}},
            "must_not": {"term": {"type": "EvsRecord"}}
        }
    }
    ,"sort": [ {"name.label": {}}]
    ,"from": 0
    ,"size": 50
}
```

## GetByPrettyUrlName

Retrieve a single `OverrideRecord` with a pretty-url name exactly matching the name parameter.

```
POST /listinginfov1/ListingInfo/_search
Content-Type: application/x-ndjson

{
    "query": {
        "bool": {
            "must": [
                {"term": {"pretty_url_name": SEARCH_STRING} },
                {"term": {"type": "OverrideRecord"} }
            ]
        }
    }
}
```


## GetByIds

Retrieve a single OverrideRecord object with a list of c-codes exactly matching the list of in the ccode parameter. Note that this version of the method requires the ccode parameter to be an exact match for the record’s codes. The evs-name version allows for a subset match.


**NOTE:** The `ID_LIST_STRING` value is a list of ccode values which are sorted into ascending order and concatenated with comma separators to form a unique ID string.  (e.g. `"C114967,C114964,C114972,C114963"`)  This is **NOT** an array, though it likely comes from one.

```
POST /listpagev1/OverrideRecord/_search
Content-Type: application/x-ndjson

{
    "query": {
        "bool": {
            "must": [
                {"term": {"unique_id": ID_LIST_STRING}},
                {"term": {"type": "OverrideRecord"} }
            ]
        }
    }
}
{
    "query": {
        "term": {"unique_id":}
    }
}
```

# LabelInformation



## GetAll

Access to all `LabelInformation` objects in the system.

```
POST /labelinformationv1/LabelInformation/_search
Content-Type: application/x-ndjson

{
    "query": {
        "match_all": {}
    }
    ,"sort": [ {"label": {}}]
    ,"from": 0
    ,"size": 20
}
```

## Get

Look up a `LabelInformation` by matching the input name against either the pretty-url name or the identifier field.

**NOTE:** The same search value is specified twice, because it's a "_should_" (i.e. Logical OR).

```
POST /labelinformationv1/LabelInformation/_search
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
