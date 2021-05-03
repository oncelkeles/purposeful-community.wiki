# POC Post Representations

Below are the examples for [mockup scenario 3](https://github.com/oncelkeles/purposeful-community/wiki/Mockups#scenario-3).

* Post Representation:
```yaml
{
    "@context": "http://schema.org/",
    "@type": "Post",
    "@id": "http://bunity.com/2021/05/02/pickle-track",
    "postType": {
        "@type": "PostType",
        "name": "Availability"
    },
    "about": {
        "@type": "Relation",
        "community": {
            "@type": "Organization",
            "name": "foodcholics",
            "url": "bunity/community/foodcholics"
        },
        "creator": {
            "@type": "Person",
            "name": "Alican Kıralı",
            "url": "bunity/user/alican-kıralı",
            "hasOccupation": {
                "@type": "Occupation",
                "name": "Student",
                "educationalCredentialAwarded": {
                    "@type": "EducationalOccupationalCredential",
                    "credentialCategory": "Bachelor of Science in Computer Science"
                }
            }
        }
    },
    "fields": {
        "@type": "PostFieldList",
        "numberOfField": 8,
        "postFields": [{
                "@type": "PostFieldItem",
                "position": 1,
                "field": {
                    "@type": "PostField",
                    "name": "Title",
                    "value": "Pickle Track"
                }
            },
            {
                "@type": "PostFieldItem",
                "position": 2,
                "field": {
                    "@type": "PostField",
                    "name": "Description",
                    "value": "Pickle Track post for Hisarüstü"
                }
            },
            {
                "@type": "PostFieldItem",
                "position": 3,
                "field": {
                    "@type": "PostField",
                    "name": "Tags",
                    "value": {
                        "@type": "TagList",
                        "tagList": [
                            "turşu", "alman", "hisarüstü"
                        ]
                    }
                }
            },
            {
                "@type": "PostFieldItem",
                "position": 4,
                "field": {
                    "@type": "PostField",
                    "name": "Ingredient",
                    "value": "Alman Tipi Turşu"
                }
            },
            {
                "@type": "PostFieldItem",
                "position": 5,
                "field": {
                    "@type": "PostField",
                    "name": "Location Sensitivity",
                    "value": {
                        "location": {
                            "@type": "Place",
                            "geo": {
                                "@type": "GeoCircle",
                                "geoMidpoint": {
                                    "@type": "GeoCoordinates",
                                    "latitude": "42.362757",
                                    "longitude": "-71.087109"
                                },
                                "geoRadius": "50"
                            }
                        }
                    }
                }
            },
            {
                "@type": "PostFieldItem",
                "position": 6,
                "field": {
                    "@type": "PostField",
                    "name": "Stores",
                    "value": {
                        "@type": "ItemList",
                        "numberOfItems": 1,
                        "itemListElement": [{
                            "@type": "ListItem",
                            "position": 1,
                            "item": {
                                "@type": "Store",
                                "value": {
                                    "storeName": "Carrefour",
                                    "stock": true,
                                    "location": {
                                        "@type": "GeoCoordinates",
                                        "latitude": "40.75",
                                        "longitude": "-71.087109"
                                    }
                                }
                            }
                        }]
                    }
                }
            }
        ]
    }
}
```

* Post Type Representation:
```yaml
{
    "@context": "http://schema.org/",
    "@type": "PostType",
    "@id": "http://bunity.com/postType/foodcholics/availability",
    "about": {
        "@type": "Relation",
        "community": {
            "@type": "Organization",
            "name": "foodcholics",
            "url": "bunity/community/foodcholics"
        },
        "creator": {
            "@type": "Person",
            "name": "Alican Kıralı",
            "url": "bunity/user/alican-kıralı",
            "hasOccupation": {
                "@type": "Occupation",
                "name": "Student",
                "educationalCredentialAwarded": {
                    "@type": "EducationalOccupationalCredential",
                    "credentialCategory": "Bachelor of Science in Computer Science"
                }
            }
        }
    },
    "postTypeName": "Availability",
    "fields": {
        "@type": "PostTypeFieldList",
        "numberOfField": 6,
        "postTypeFields": [{
                "@type": "PostTypeFieldItem",
                "position": 1,
                "field": {
                    "@type": "PostTypeField",
                    "postTypeField": {
                        "@type": "ItemList",
                        "name": "Title",
                        "required": true,
                        "editable": false,
                        "dataType": "Text"
                    }
                }
            },
            {
                "@type": "PostTypeFieldItem",
                "position": 2,
                "field": {
                    "@type": "PostTypeField",
                    "postTypeField": {
                        "@type": "ItemList",
                        "name": "Description",
                        "required": false,
                        "editable": false,
                        "dataType": "Text"
                    }
                }
            },
            {
                "@type": "PostTypeFieldItem",
                "position": 3,
                "field": {
                    "@type": "PostTypeField",
                    "name": "Tags",
                    "required": false,
                    "editable": false,
                    "dataType": "Text"
                }
            },
            {
                "@type": "PostFieldItem",
                "position": 4,
                "field": {
                    "@type": "PostField",
                    "name": "Ingredient",
                    "value": "Alman Tipi Turşu"
                }
            },
            {
                "@type": "PostFieldItem",
                "position": 5,
                "field": {
                    "@type": "PostField",
                    "name": "Location Sensitivity",
                    "value": {
                        "location": {
                            "@type": "Place",
                            "geo": {
                                "@type": "GeoCircle",
                                "geoMidpoint": {
                                    "@type": "GeoCoordinates",
                                    "latitude": "42.362757",
                                    "longitude": "-71.087109"
                                },
                                "geoRadius": "50"
                            }
                        }
                    }
                }
            },
            {
                "@type": "PostFieldItem",
                "position": 6,
                "field": {
                    "@type": "PostField",
                    "name": "Stores",
                    "value": {
                        "@type": "ItemList",
                        "numberOfItems": 1,
                        "itemListElement": [{
                            "@type": "ListItem",
                            "position": 1,
                            "item": {
                                "@type": "Store",
                                "value": {
                                    "storeName": "Carrefour",
                                    "stock": true,
                                    "location": {
                                        "@type": "GeoCoordinates",
                                        "latitude": "40.75",
                                        "longitude": "-71.087109"
                                    }
                                }
                            }
                        }]
                    }
                }
            }
        ]
    }
}
```
