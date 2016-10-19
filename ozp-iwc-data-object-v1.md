## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-data-object v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-data-object-v1%2Bjson.json)

## Description
An object storage element in the data.api

## Fields
The intents handler adds the following fields to the intents definition:

Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
*            | Object,String | optional | the value stored in the data.api
persist      | Boolean | optional | If true the value persists to the data.api backend

## Sample
    {
      lastPurchase: "New Shoes",
      price: 599,
      persist: true
    }
  
      