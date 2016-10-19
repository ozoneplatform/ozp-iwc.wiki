## Summary
Info | Data
--------|------
**Content Type** | [application/vnd.ozp-iwc-address-list-v1+json](https://github.com/ozoneplatform/ozp-data-schemas/blob/master/schema/vnd.ozp-iwc-address-list-v1%2Bjson.json)

## Description
A list of registered participant addresses on the IWC.

## Fields
Field        | Content  |  Value   | Description
-------------|:--------:|:--------:|-------------------------
{root}        |  [string]  |required|  A list of [[ozp-iwc-address-v1]]  resources that make up the IWC's participants.


## Sample
```
[
  "/address/23843e00.dd1c86e2",
  "/address/9b1e72bc.dd1c86e2",
  "/address/dec463b4.dd1c86e2",
  "/address/dc3f160a.dd1c86e2",
  "/address/2afb72c1.dd1c86e2",
  "/address/3ca6566a.83d6c4ba",
  "/address/55064ebe.83d6c4ba",
  "/address/6082b50.83d6c4ba",
  "/address/98bd80a4.83d6c4ba",
  "/address/4c4bac1b.83d6c4ba",
  "/address/e001a00c.83d6c4ba"
]
```