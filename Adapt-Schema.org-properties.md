## About properties

A property in Schema.org is what we commonly call an attribute in Schema4i.org. These are the properties of an object, i.e. the instance that is formed on the basis of a type declaration. For example, a `Person` has the `GivenName` property. The meaning of this attribute in S4i is specified by `@id` with the value of `http://schema.org/givenName`. So its excatly the same meaning like in Schema.org.

## How to adapt properties for S4i

If we want to adopt properties defined in Schema.org according to Schema4i.org, the property itself does not have to be adopted. Instead, the name is taken from Schema.org and declared as an attribute in the S4i object. The first letter must be capitalized because S4i uses _PascalCase_ instead of _camelCase_, which changes the syntax but not the meaning, since the `@id` per URL refers to the meaning of Schema.org. In addition, at least one permissible data type must be declared with `@type`. Usually, the data type is also referenced by URL on Schema.org. In the simplest case, this results in the following example:

###  Sample: Declaration of the GivenName attribute adopting Schema.org
```json
{
    "type": "Person",
    "uri": "http://schema4i.org/Person",
    "description": "A person ...",
    "links": [{
        "url": "http://schema.org/Person",
        "description": "Original Schema.org type"
    }],
    "parents": [
        { "@id": "http://schema4i.org/Order#Customer" }
    ],
    "base": [
        { "@id": "http://schema4i.org/Thing" }
    ],
    "multipletypes": {},
    "context": {
        "@context": {
            "@version": 1.1,
            "s4i": "http://schema4i.org/",
            "schema": "http://schema.org/",
            "Person": "schema:Person",
            "GivenName": {
                "@id": "schema:givenName",
                "@type": "schema:Text"
            }
        }
    },
    "playground": [{
        "title": "A GivenName of a Person",
        "tab": "tab-expanded",
        "input": {
            "@context": {},
            "@type": "Person",
            "GivenName": "Max"
        },
        "context": {}
    }]
}
```

