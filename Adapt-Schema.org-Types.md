## About types

In the Schema.org vocabulary, classes are represented as types. These types define the properties that an object of this type can have and their data types. These types are called objects in Schema4i.org. If types are missing in Schema4i.org, the rule applies that any types available on Schema.org are adopted according to Schema4i.

## How to adapt types to S4i

In order to inherit a type from Schema.org, it is necessary to create a new object in the Schema4i.org vocabulary. The documentation is to be accepted. Since S4i is used extensively in the insurance industry and for programming interfaces, it may be necessary to expand the documentation in some cases. This means that S4i objects basically have the same meaning as Schema.org types, but may have industry-specific definitions of meaning.

The basic rule is that if possible, only the properties of a type from Schema.org that you actually need should be taken over. It is therefore not necessary to transfer all properties of the type to the S4i type. The Schema.org type `Person` with the technical meaning of `http://schema.org/Person` becomes an object `Person` in S4i with the same technical meaning of `http://schema4i.org/Person`.

To make a type from Schema.org available to Schema4i.org, you need to write a declaration file for S4i and submit it as a pull request. The declaration for person is shown below.

### Example: Adopt Person from Schema.org
```json
{
    "type": "Person",
    "uri": "http://schema4i.org/Person",
    "description": "A person (alive, dead, undead, or fictional). In the insurance industry a person usually is a natural person on a life cycle of an insurance contract like a policyholder, the insured person or someone who claims. It can also be an insurance broker or an employee of an insurance company.",
    "links": [{
        "url": "http://schema.org/Person",
        "description": "Original Schema.org type"
    }],
    "parents": [
        { "@id": "http://schema4i.org/Action#Agent" },
        { "@id": "http://schema4i.org/Action#Participant" },
        { "@id": "http://schema4i.org/Invoice#Broker" },
        { "@id": "http://schema4i.org/Invoice#Customer" },
        { "@id": "http://schema4i.org/Invoice#Provider" },
        { "@id": "http://schema4i.org/Order#Customer" }
    ],
    "base": [
        { "@id": "http://schema4i.org/Thing" }
    ],
    "multipletypes": {
        "MemberOf": [
            { "@id": "http://schema4i.org/Organization" },
            { "@id": "http://schema4i.org/ProgramMembership" }
        ],
        "KnowsAbout": [
            { "@id": "http://schema.org/Text" },
            { "@id": "http://schema4i.org/Thing" }
        ],
        "HasOccupation": [
            { "@id": "http://schema4i.org/Occupation" },
            { "@id": "http://schema4i.org/EmployeeRole" }
        ]
    },
    "context": {
        "@context": {
            "@version": 1.1,
            "s4i": "http://schema4i.org/",
            "schema": "http://schema.org/",
            "oo": "https://schema.openontology.org/",
            "Person": "schema:Person",
            ...
            "Address": {
                "@id": "schema:address",
                "@type": "s4i:PostalAddress"
            },
            ...
            "Gender": {
                "@id": "schema:gender",
                "@type": "@vocab",
                "@context": {
                    "@vocab": "schema:"
                }
            }
        }
    },
    "playground": [{
        "title": "A maximum Person",
        "tab": "tab-expanded",
        "input": {
            "@context": [
                "http://schema4i.org/Thing.jsonld",
                "http://schema4i.org/Person.jsonld",
                "http://schema4i.org/Occupation.jsonld"
            ],
            "@type": "Person",
            ...
            "Address": {},
            ...
            "Gender": "Male",
            ...
        },
        "context": {}
    }]
}
```