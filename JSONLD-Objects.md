# JSONLD Objects
The jsonld objects for community, community data type and community data can be found below

* ###  community.jsonld
```yaml
{
    "@context": {
      "oa": "http://www.w3.org/ns/oa#",
      "sc": "https://schema.org/",
      "name": "sc:name",
      "description": "sc:description",
      "@id": "sc:url",
      "tags": 
      {
        "@type": "oa:tagging",
        "@container": "list"
      },
      "creator" : {
        "@type": "sc:Person",
        "@id": "sc:url"
      },
      "members": {
        "@type": "sc:Person",
        "@id": "sc:url",
        "@container": "list"
      },
      "organizers": {
        "@type": "sc:Person",
        "@id": "sc:url",
        "@container": "list"
      },
      "isPublic": "sc:Boolean",
      "cdt": "communityDataType.jsonld",
      "cd": "communityData.jsonld",
      "communityDataTypes": {
        "@type": "cdt:communityDataTypeFields",
        "@container": "list"
      },
      ///
      "posts": {
        "@type": "cd:Person",
        "@id": "sc:url",
        "@container": "list"
      },
      ///
      "createdAt": "sc:Date",
    },
    "type": "Community"
  }
```

* ### communityDataType.jsonld
```yaml
{
    "@context": {
      "oa": "http://www.w3.org/ns/oa#",
      "sc": "https://schema.org/",
      "title": "sc:name",
      "description": "sc:description",
      "@id": "sc:url",
      "tags": {
        "@type": "oa:tagging",
        "@container": "list"
      },
      "creator" : {
        "@type": "sc:Person",
        "@id": "sc:url"
      },
      "geoLocation": "sc:Place",
      "date": "sc:Date",
      "text": "sc:Text",
      "checked": "sc:Boolean",
      "cdt": "communityDataType.jsonld",
      "communityDataTypeFields": {
        "fieldName": "sc:Text",
        "fieldType": {
          "type": "Choice",
          "items": [
            {
              "item": "pst:GeoLocation",
            },
            {
              "item": "pst:Date",
            },
            {
              "item": "pst:Text",
            },
          ] 
        },
        "fieldIsRequired": "sc:Boolean",
        "fieldIsEditable": "sc:Boolean",
        "@container": "list"
      },
      "createdAt": "sc:Date",
      "updatedAt": "sc:Date",
    },
    "type": "CommunityDataType"
  }
```

* ### communityData.jsonld
```yaml
{
    "@context": {
      "oa": "http://www.w3.org/ns/oa#",
      "sc": "https://schema.org/",
      "cdt": "communityDataType.jsonld",
      "cdtFields": "cdt:communityDataTypeFields",
      "ct": "community.jsonld",
      "title": "sc:name",
      "description": "sc:description",
      "@id": "sc:url",
      "tags": {
        "@type": "oa:tagging",
        "@container": "list"
      },
      "creator" : {
        "@type": "sc:Person",
        "@id": "sc:url"
      },
      "community": {
        "@type": "ct:type",
        "@id": "sc:url"
      },
      "communityDataType": {
        "@type": "cdt:type",
        "@id": "sc:url",
        "id": "@id"
      },
      "communityDataFields": {
        "label": "sc:name",
        "value": "sc:DataType",
        "@container": "list"
      },
      "createdAt": "sc:Date",
      "updatedAt": "sc:Date",
    },
    "type": "CommunityData"
  }
```