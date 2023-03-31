## About attributes or properties

Its called "property" in Schema.org and "attribute" in Schema4i.org, but the meaning is the same. An attribute is part of an object and spoken in Schema.org its a property of a type. A `Person` has the `GivenName` property. Most of the times S4i [adopts properties from Schema.org](https://github.com/b-ox/schema4i.org/wiki/Adapt-Schema.org-properties). But sometimes there is no property there to adopt. In this case we need to build a new one for S4i.

## How to add a new property to S4i

Basically, new attributes are only included if they have not already been defined in Schema.org in one way or another. It is also possible to use Schema.org properties whose status is still pending. 

If you want to include a new attribute in the S4i data model, you must derive it from the Property type according to http://schema4i.org/Property. Attributes must always be referenced on at least one object. The objects in which the attribute is required must also be adjusted accordingly. In addition, the example for the object must be adapted. A data type should be defined as precisely as possible for an attribute. If no objects are referenced, the simple data types available in Schema.org such as http://schema.org/Text or http://schema.org/Number or similar should be used there.

### Example: How to build a new property / attribute in S4i
```json
{
    "type": "AdditionalName",
    "uri": "http://schema4i.org/AdditionalName",
    "description": "An additional name for an Organization...",
    "links": [{
        "url": "http://schema.org/additionalName",
        "description": "Original Schema.org type"
    }],
    "parents": [
        { "@id": "http://schema4i.org/Organization#AdditionalName" }
    ],
    "base": [
        { "@id": "http://schema4i.org/Property" }
    ],
    "multipletypes": {},
    "context": {
        "@context": {
            "@version": 1.1,
            "s4i": "http://schema4i.org/",
            "schema": "http://schema.org/",
            "AdditionalName": {
                "@id": "s4i:AdditionalName",
                "@type": "schema:Text"
            }
        }
    },
    "playground": [{
        "title": "An AdditionalName",
        "tab": "tab-expanded",
        "input": {
            "@context": [
              "http://schema4i.org/Organization.jsonld",
              "http://schema4i.org/Thing.jsonld"
            ],
            "@type": "Organization",
            "AdditionalName": "c/o b-tix GmbH"
        },
        "context": {}
    }, {
        "title": "Array of AdditionalName",
        "tab": "tab-expanded",
        "input": {
            "@context": {},
            "AdditionalName": ["c/o b-tix GmbH", "4. Etage"]
        },
        "context": {}
    }]
}
```