## About enumerations

In the Schema.org vocabulary, each entry in an enumeration has a globally unique ID. The value of a field whose data type is an enumeration corresponds to a URL and not a simple character string value. 

For example, the `gender` of a `Person` in Schema.org is defined as a multitype whose field value can be a text value or an entry from an enumeration. Accordingly, the data types `Text` and `GenderType` were defined there as permissible data types. `GenderType` in turn defines the enumeration and contains the allowed values `Male` and `Female`. 

## How to adapt enumerations for S4i

If we want to adopt this enumeration according to Schema4i.org, the enumeration itself does not have to be adopted. Instead, the data type in Schema4i is to be defined as `@vocab` and add an additional field-specific `@context` pointing to Schema.org as the vocabulary to use, as in the following example:

### Sample
```json
"Gender": {
  "@id": "schema:gender",
  "@type": "@vocab",
  "@context": {
    "@vocab": "schema:"
  }
}
```

By the way, the fact that only the namespace prefix `schema:` is used is not an error, but correct. If the corresponding JSON document is provided with JSON-LD annotation according to Schema4i standard and processed with a special JSON-LD parser, the field value such as for example, `Male` resolves to `http://schema.org/Male`, which corresponds exactly to the globally unique technical meaning of Schema.org for the item of the enumeration.

### JSON reprensentation of a Person with JSON-LD annotation
```json
{
  "@context": "http://schema4i.org/Person.jsonld",
  "@type": "Person",
  "Gender": "Male"
}
```

### JSON-LD representation of a Person
```json
[
  {
    "@type": [
      "http://schema.org/Person"
    ],
    "http://schema.org/gender": [
      {
        "@id": "http://schema.org/Male"
      }
    ]
  }
]
```