###This table is cheat-sheet for intent naming. 
This page will be updated with common type/sub-type formats to aid developers in how to validate the data their intent handlers receive. 

####To help add to the table:
1. Open an [issue](http://www.github.com/ozoneplatform/ozp-iwc/issues) with the data type/subtype, proposed format, and a description. 
2. If the format is not definable in under 2 sentences (ie.: has schema documentation) please host the schema as a [gist](https://gist.github.com/) and include in the issue. 

**Version numbering is included in the table but is not currently used in the IWC**. For the time being it will mark as historical reference of any advancements made to a type's format (only increasing version if format is not backwards compatible, which will only be approved under heavy review/community desire).

***

| Type     | Sub-Type| Description| Format | Version |
|----------|---------|------------|--------|---------|
| json     | array   | JSON valid array | array containing any valid [JS primitive](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Data_types) values.| 0|