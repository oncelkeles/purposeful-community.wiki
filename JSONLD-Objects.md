# JSONLD Objects
The .jsonld object are stored on the web. You can reach these files from the links below:
* [Community](http://soslab.cmpe.boun.edu.tr/ontologies/community.jsonld)
* [Community Data Type](http://soslab.cmpe.boun.edu.tr/ontologies/communityDataType.jsonld)
* [Community Data(post)](http://soslab.cmpe.boun.edu.tr/ontologies/communityData.jsonld)

The jsonld objects for community, community data type and community data can be found below

* ###  communityDataType.jsonld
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
      "number": "sc:Number",
      "select": {
        "options": {
          "@type": "sc:Text",
          "@container": "list"
        }
      },
      "cdt": "communityDataType.jsonld",
      "communityDataTypeFields": {
        "fieldName": "sc:Text",
        "fieldType": {
          "type": "Choice",
          "items": [
            {
              "item": "cdt:geoLocation",
            },
            {
              "item": "cdt:date",
            },
            {
              "item": "cdt:text",
            },
            {
              "item": "cdt:number",
            },
            {
              "item": "cdt:select",
            },
            {
              "item": "cdt:checked",
            },
            {
              "item": "cdt:type",
            }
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

* ### community.jsonld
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
        "dataType": {
          "type": "Choice",
          "items": [
            {
              "item": "cdt:geoLocation",
            },
            {
              "item": "cdt:date",
            },
            {
              "item": "cdt:text",
            },
            {
              "item": "cdt:number",
            },
            {
              "item": "cdt:select",
            },
            {
              "item": "cdt:checked",
            },
            {
              "item": "cdt:type",
            }
          ] 
        },
        "@container": "list"
      },
      "createdAt": "sc:Date",
      "updatedAt": "sc:Date",
    },
    "type": "CommunityData"
  }
```