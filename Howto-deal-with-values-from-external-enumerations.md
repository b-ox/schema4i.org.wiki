## About other vocabularies

In many cases it makes sense to use meanings from other vocabularies. That's why Schema4i.org makes extensive use of Schema.org and others like RESO. But it is not always necessary or possible to adopt all external lists and their permissible values in the Schema4i.org vocabulary, for example. When it comes to Linked Data, it is precisely about linking data to one another in order to enable computer programs to navigate and obtain more information. S4i therefore provides a basic way of transporting such references to a different vocabulary or a third standard in JSON-LD documents.

Although we want to include as many data definitions as possible in the S4i, we cannot achieve completeness. For example, this is always required where it is almost impossible to generate a complete list of values that is valid for all use cases. Therefore a referencing mechanism was developed in S4i in order to include external lists and their values in a correct manner. This is relevant, for example, if value lists from the real estate standard RESO or the insurance standards like BiPRO or from company-specific lists are to be used.

## How to use values of third-party vocabularies or standards

The basic principle to adopt lists and values from other vocabs or standard is using `Reference`. The `Reference` attribute is part of `Thing`. This means that this attribute is available in all types that derive from `Thing`. So you can add a reference to any object. This is used, for example, to record an object's identifier from a third party. 

In some cases, Schema4i.org deliberately allows the data type `DefinedTerm` and thus allows values to be entered in the `TermCode` attribute. The `InDefinedTermSet` attribute must then specify the list from which this value originates. The `DefinedTermSet` object used there then contains the `@id` attribute, which contains the unique meaning of the list. The value is typically a URL containing the provider's domain and a path that references the list. In Linked Data / JSON-LD the `@id` should also be requestable, although this is not a hard requirement. If the URL can be called, the meaning described in HTML is usually returned. As said, that doesn't have to be the case. It is important that the URL reflects the unique meaning and a unique identifier of the list. 

### Example: Using Reference in Defect of a Building

In this example you can see that the value from `TermCode` comes from the `DefinedTermSet` with the `@id` and value `http://www.bipro.net/namespace/datenTypen#ST_Mangelart`. This means that the meaning is specified in an external standard. This is an example of a URL that is not accessible. Only the meaning is clearly defined via the URL. In this case, the URL corresponds to the XML namespace of the XML schema `bipro-datentypen.xsd` and the SimpleType `ST_Mangelart` defined there.

```json
{
  "@context": [
    "http://schema4i.org/Building.jsonld",
    "http://schema4i.org/Place.jsonld",
    "http://schema4i.org/Defect.jsonld",
    "http://schema4i.org/DefinedTerm.jsonld",
    "http://schema4i.org/DefinedTermSet.jsonld",
    "http://schema4i.org/Thing.jsonld",
    {
      "InDefinedTermSet": {
        "@id": "http://schema.org/inDefinedTermSet",
        "@type": "DefinedTermSet"
      }
    }
  ],
  "@type": "Building",
  "Defect": {
    "@type": "Defect",
    "Reference": {
      "@type": "DefinedTerm",
        "TermCode": "03",
        "Name": "Dach",
        "InDefinedTermSet": {
          "@type": "DefinedTermSet",
          "@id": "http://www.bipro.bet/namespace/datentypen#ST_Mangelart"
        }
      }
    }
  }
}
```

**Important**   
Please note that in the `@context` the `InDefinedTermSet` attribute has been typed with the meaning of `http://schema.org/inDefinedTermSet`. This is necessary because unlike in Schema.org in S4i the `InDefinedTermSet` attribute is a so-called multitype and can optionally have the data type according to `http://schema.org/URL` and `http://schema4i.org/DefinedTermSet`. For this reason, the declarations are first loaded via URL and later redefined, because the `@type` is not defined in the declaration of `DefinedTerm` at `http://schema4i.org/DefinedTerm.jsonld`. 

However, according to the documentation at [http://schema4i.org/DefinedTerm](http://schema4i.org/DefinedTerm), `InDefinedTermSet` can be of type `URL` or `DefinedTermSet`. In order for the JSON-LD parser to recognize the data type correctly, we have to decalre the type. Therefore an object must be added in the context that declares the data type used in the concrete instance. In our samples we only use `DefinedTermSet` instead of simply using the URL, because it's more Linked Data than just using the Schema.org URL type. On the other way it's not wrong to use the meaning identifier directly as value of `InDefinedTermSet`.

Please also make sure that you always transfer the meaning of the key in natural language in the attribute `Name` of an instance in which you use `Reference`. This makes it easier for a client to represent the key in a user interface if it has not implemented the referenced standard itself. In this case the client cannot translate the key technically, but show the meaning of the key using the value of `Name`.

### Example: Using Reference in CurrentUse of a Building

In other (rare) cases it can happen that S4i uses this principle of referencing itself. This is necessary, for example, if a certain complexity has to be mapped, as in the following example. 

Here you can see that the `PropertyValue` object is used to express that usage is 50 percent. This type was inherited from Schema.org. Schema.org provides the `propertyID` attribute, which can be used to define a URL to an external standard. This is a mechanism by Schema.org to include external standards, but it is not used consistently. This is also the reason why it was initially adopted in Schema4i.org and later removed again. Instead, the referencing mechanism was introduced via the `Reference` attribute. 

In the following example you can see that the `TermCode` value represents the meaning of the `PropertyValue` and comes from the `DefinedTermSet` with the value `http://schema4i.org/EnumBuildingUseCode`, an enumeration defined in S4i itself.

```json
{
  "@context": [
    "http://schema4i.org/Building.jsonld",
    "http://schema4i.org/Place.jsonld",
    "http://schema4i.org/PropertyValue.jsonld",
    "http://schema4i.org/DefinedTerm.jsonld",
    "http://schema4i.org/DefinedTermSet.jsonld",
    "http://schema4i.org/Thing.jsonld"
  ],
  "@type": "Building",
  "CurrentUse": {
    "@type": "PropertyValue",
    "Reference": {
      "@type": "DefinedTerm",
      "TermCode": "Commercial",
      "Name": "gewerblich",
      "InDefinedTermSet": {
        "@type": "DefinedTermSet",
        "@id": "http://schema4i.org/EnumBuildingUseCode"
    },
    "Value": 50,
    "UnitCode": "P1"
  }
}
```

### Example: Using Reference as external identifier for an Order

There's another use case. You can provide an `Order` object for example with an `Identifier` that corresponds to its own order number and also use a `Reference` to transport the number of the order in a third-party system. Since you can fill each attribute with a value or an array of values in JSON-LD, multiple references can also be mapped at the same time.

In the following example you can see that two `TermCode`s come from different "lists" from different providers as a reference. This shows that orders are nothing more than a list of order objects whose entries have a unique value, the `TermCode`. In this way you can clearly reference any type of list such as customer lists, contract lists, damage lists, etc. via `Reference` and record the respective transaction numbers.

```json
{
  "@context": [
    "http://schema4i.org/Order.jsonld",
    "http://schema4i.org/DefinedTermSet.jsonld",
    "http://schema4i.org/Thing.jsonld"
  ],
  "@type": "Order",
  "Identifier": "4711",
  "Reference": [{
    "@type": "DefinedTerm",
    "TermCode": "P14712",
    "Name": "Antragsnummer P14712",
    "InDefinedTermSet": {
      "@type": "DefinedTermSet",
      "@id": "http://www.provider1.name/orders"
    }
  }, {
    "@type": "DefinedTerm",
    "TermCode": "P24713",
    "Name": "Antragsnummer P24713",
    "InDefinedTermSet": {
      "@type": "DefinedTermSet",
      "@id": "http://www.provider2.name/orders"
    }
  }]
}
```

