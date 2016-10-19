## Summary
Info | Data
--------|------
**Content Type** | application/ozpIwc-base-object-v1+json

## Description
The base type of ozp-iwc objects.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
links        |  object  | optional | A list of relevant URIs, where the key is is the link type and the value is a URI or list of URIs.
links.self   |   URI    | optional | The URI of this object.

## Sample
    {
      links: {
        self: "http://example.com/foo.json",
        helpDocumentation: "http://example.com/help"
      }
    }